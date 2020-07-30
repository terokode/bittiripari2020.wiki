`import pygame`

`x = 100`
`y = 100`
`c_x = 100`
`c_y = 100`

`pygame.init()`

`screen = pygame.display.set_mode((800,600))`

`pygame.display.set_caption("Mun peli")`

`clock = pygame.time.Clock()`

`running = True`

`# Game loop`
`while running:`
    `for event in pygame.event.get():`
        `if event.type == pygame.QUIT:`
            `running = False`

        `if event.type == pygame.KEYDOWN:`
            `if event.key == pygame.K_LEFT:`
                `x = x - 5  # x -= 5`
            `if event.key == pygame.K_RIGHT:`
                `x = x + 5  # x += 5`
        

    `image = pygame.image.load('hammer.png')`
    `# RGB`
    `white = (255, 255, 255)`
    `screen.fill(white) `

    `screen.blit(image, (x, y))`
    `# Color = RGB`
    `c_x += 1  # c_x = c_x + 1`
    `c_y += 1  # c_y = c_y + 1`
    `pygame.draw.circle(screen, (255, 0, 0), (c_x,c_y), 100)`

    `pygame.display.update()`
    `#FPS`
    `clock.tick(60)`