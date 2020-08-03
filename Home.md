```
import pygame

pygame.init()

screen = pygame.display.set_mode( (800, 600) )
pygame.display.set_caption('Mun peli')

image = pygame.image.load('spaceship.png') 

running = True

x = 50
y = 100

while running:  # runnig == True
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_LEFT:
                x = x - 5
            if event.key == pygame.K_RIGHT:
                x = x + 5

    # RGB
    screen.fill( (0, 0, 0) )

    screen.blit(image, (x, y))

    pygame.display.update()

```