# Entrega-4

from machine import Pin, I2C, PWM, Timer
import ssd1306, framebuf, time, urandom
from logo import fb_logo # Logo

#Hardware

i2c = I2C(0, scl=Pin(22), sda=Pin(21))
oled = ssd1306.SSD1306_I2C(128, 64, i2c)

btn_up = Pin(32, Pin.IN, Pin.PULL_UP)
btn_down = Pin(33, Pin.IN, Pin.PULL_UP)
btn_start = Pin(25, Pin.IN, Pin.PULL_UP)

buzzer = PWM(Pin(26))
buzzer.duty_u16(0)

# Inicio logo

oled.fill(0)
oled.blit(fb_logo, 0, 0)
oled.show()
time.sleep(2)

# Sprites (8x8)

PLAYER = bytearray([
    0b00011000,
    0b00111100,
    0b01111110,
    0b11111111,
    0b01111110,
    0b00111100,
    0b00100100,
    0b01000010
])
fb_player = framebuf.FrameBuffer(PLAYER, 8, 8, framebuf.MONO_HLSB)

OBSTACLE = bytearray([
    0b01111110,
    0b11111111,
    0b11011011,
    0b11111111,
    0b11111111,
    0b01111110,
    0b00111100,
    0b00111100
])
fb_obstacle = framebuf.FrameBuffer(OBSTACLE, 8, 8, framebuf.MONO_HLSB)

# Variables del juego

STATE_MENU = 0
STATE_GAME = 1
STATE_PAUSE = 2
STATE_OVER = 3
STATE_NEXT_PLAYER = 4
STATE_FINAL_RESULT = 5

state = STATE_MENU
player_y = 28
score = 0
obstacles = []
speed = 2
mode = 0  # 0=Clasico, 1=Multijugador, 2=Hardcore
game_start_time = 0
last_spawn = time.ticks_ms()
next_speed_increase = 100

# Variables multijugador
current_player = 1
score_p1 = 0
score_p2 = 0

# Fondo de estrellas 

stars = [[urandom.getrandbits(7), urandom.getrandbits(6)] for _ in range(25)]

def draw_background():
    for s in stars:
        s[0] -= 1
        if s[0] < 0:
            s[0] = 127
            s[1] = urandom.getrandbits(6)
        oled.pixel(s[0], s[1], 1)

# Efectos de sonido

def beep(freq=1000, duration=100, volume=30000):
    buzzer.freq(freq)
    buzzer.duty_u16(volume)
    time.sleep_ms(duration)
    buzzer.duty_u16(0)

# Musica tipo 8-bits

melody = [659, 494, 523, 587, 659, 659, 659, 0,
          494, 494, 494, 0, 523, 587, 659, 0]
melody_index = 0
music_enabled = False

def play_music(timer):
    global melody_index
    if not music_enabled:
        buzzer.duty_u16(0)
        return
    note = melody[melody_index]
    if note > 0:
        buzzer.freq(note)
        buzzer.duty_u16(10000)
    else:
        buzzer.duty_u16(0)
    melody_index = (melody_index + 1) % len(melody)

music_timer = Timer(0)
music_timer.init(period=180, mode=Timer.PERIODIC, callback=play_music)


# Funciones

def draw_player():
    oled.blit(fb_player, 10, player_y)

def spawn_obstacle():
    y = urandom.randint(0, 56)
    obstacles.append([120, y])
    beep(1500, 30, 20000)

def draw_obstacles():
    for obs in obstacles:
        oled.blit(fb_obstacle, obs[0], obs[1])

def check_collision():
    for obs in obstacles:
        if (10 < obs[0] + 8 and 10 + 8 > obs[0] and
            player_y < obs[1] + 8 and player_y + 8 > obs[1]):
            return True
    return False


# LOOP

while True:
    oled.fill(0)

    # Menu inicio
    if state == STATE_MENU:
        music_enabled = False
        oled.text("STAR DODGER", 20, 0)
        oled.text("> Clasico", 20, 20 if mode == 0 else 30)
        oled.text("> Multijugador", 20, 20 if mode == 1 else 40)
        oled.text("> Hardcore", 20, 20 if mode == 2 else 50)
        oled.text("Start para jugar", 0, 56)

        if not btn_up.value():
            mode = (mode - 1) % 3
            beep(800, 80)
            time.sleep_ms(200)
        if not btn_down.value():
            mode = (mode + 1) % 3
            beep(800, 80)
            time.sleep_ms(200)
        if not btn_start.value():
            state = STATE_GAME
            obstacles.clear()
            score = 0
            player_y = 28
            speed = 2
            next_speed_increase = 100
            game_start_time = time.ticks_ms()
            beep(1200, 150)
            music_enabled = True
            time.sleep_ms(200)

            # Configuración según modo
            if mode == 0:  # Clásico
                speed = 2
                spawn_interval = 1500
            elif mode == 1:  # Multijugador
                current_player = 1
                score_p1 = 0
                score_p2 = 0
                speed = 3
                spawn_interval = 1200
            elif mode == 2:  # Hardcore
                speed = 5
                spawn_interval = 600
                next_speed_increase = 50

    # Juego principal
    elif state == STATE_GAME:
        if not btn_up.value() and player_y > 0:
            player_y -= 2
            beep(2000, 15, 15000)
        if not btn_down.value() and player_y < 56:
            player_y += 2
            beep(1800, 15, 15000)

        if time.ticks_diff(time.ticks_ms(), last_spawn) > spawn_interval:
            spawn_obstacle()
            if mode == 2 and urandom.getrandbits(2) == 0:
                spawn_obstacle()
            last_spawn = time.ticks_ms()

        for obs in obstacles:
            obs[0] -= speed
        obstacles[:] = [o for o in obstacles if o[0] > -8]

        draw_background()
        draw_player()
        draw_obstacles()

        score += 1
        oled.text("Score: {}".format(score), 0, 0)
        if mode == 1:
            oled.text("P{}".format(current_player), 110, 0)

        if score >= next_speed_increase:
            speed += 1
            next_speed_increase += (50 if mode == 2 else 100)
            beep(2500, 150)
            oled.text("Speed UP!", 40, 20)
            oled.show()
            time.sleep_ms(200)

        if check_collision():
            for _ in range(3):
                oled.fill(0)
                oled.show()
                time.sleep_ms(100)
                draw_background()
                draw_player()
                draw_obstacles()
                oled.show()
                time.sleep_ms(100)
            beep(200, 400)
            music_enabled = False

            if mode == 1:  # Multijugador
                if current_player == 1:
                    score_p1 = score
                    current_player = 2
                    state = STATE_NEXT_PLAYER
                else:
                    score_p2 = score
                    state = STATE_FINAL_RESULT
            else:
                state = STATE_OVER

        if not btn_start.value():
            state = STATE_PAUSE
            music_enabled = False
            beep(1000, 80)
            time.sleep_ms(200)

    # Pausa
    elif state == STATE_PAUSE:
        oled.text("PAUSA", 50, 28)
        if not btn_start.value():
            state = STATE_GAME
            music_enabled = True
            beep(1200, 100)
            time.sleep_ms(200)

    # Siguiente jugador
    elif state == STATE_NEXT_PLAYER:
        oled.text("Fin Jugador 1", 20, 20)
        oled.text("Puntaje: {}".format(score_p1), 20, 40)
        oled.text("Start: Jugador 2", 5, 56)
        if not btn_start.value():
            state = STATE_GAME
            obstacles.clear()
            score = 0
            player_y = 28
            speed = 3
            next_speed_increase = 100
            music_enabled = True
            beep(1000, 150)
            time.sleep_ms(300)

    # Resultado final
    
    elif state == STATE_FINAL_RESULT:
        oled.text("RESULTADO FINAL", 10, 10)
        oled.text("P1: {}".format(score_p1), 20, 30)
        oled.text("P2: {}".format(score_p2), 70, 30)

        if score_p1 > score_p2:
            oled.text("GANA P1!", 35, 50)
            beep(2500, 150)
            beep(3000, 200)
        elif score_p2 > score_p1:
            oled.text("GANA P2!", 35, 50)
            beep(2000, 150)
            beep(2300, 200)
        else:
            oled.text("EMPATE!", 40, 50)
            beep(1500, 300)

        oled.show()
        time.sleep(2)
        oled.text("Start=Menu", 20, 56)
        if not btn_start.value():
            state = STATE_MENU
            beep(600, 150)
            time.sleep_ms(200)

    # Game over
    elif state == STATE_OVER:
        music_enabled = False
        oled.text("GAME OVER", 30, 20)
        oled.text("Score: {}".format(score), 30, 40)
        oled.text("Start=Menu", 20, 56)
        if not btn_start.value():
            state = STATE_MENU
            beep(600, 150)
            time.sleep_ms(200)

    oled.show()
    time.sleep_ms(50)
