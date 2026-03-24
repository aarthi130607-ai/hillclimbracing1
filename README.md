# hillclimbracing1
import pygame
import math
import random

# Initialize Pygame
pygame.init()

# Screen dimensions
SCREEN_WIDTH = 800
SCREEN_HEIGHT = 600
screen = pygame.display.set_mode((SCREEN_WIDTH, SCREEN_HEIGHT))
pygame.display.set_caption("Hill Climb Racing - Educational Demo")

# Colors
WHITE = (255, 255, 255)
BLACK = (0, 0, 0)
RED = (255, 0, 0)
BLUE = (0, 100, 255)
GREEN = (34, 139, 34)
GRAY = (128, 128, 128)
YELLOW = (255, 255, 0)

# Clock
clock = pygame.time.Clock()
FPS = 60

# Car class
class Car(pygame.sprite.Sprite):
    def __init__(self, x, y):
        super().__init__()
        self.width = 40
        self.height = 20
        self.image = pygame.Surface((self.width, self.height))
        self.image.fill(RED)
        self.rect = self.image.get_rect()
        self.x = x
        self.y = y
        self.rect.x = self.x
        self.rect.y = self.y
        
        # Physics
        self.velocity_x = 0
        self.velocity_y = 0
        self.acceleration = 0.3
        self.friction = 0.95
        self.gravity = 0.5
        self.max_speed = 15
        self.angle = 0
        self.fuel = 100
        
    def handle_input(self, keys):
        if keys[pygame.K_LEFT]:
            self.velocity_x -= self.acceleration
        if keys[pygame.K_RIGHT]:
            self.velocity_x += self.acceleration
        if keys[pygame.K_UP]:
            self.velocity_y -= self.acceleration
            self.fuel -= 0.5
            self.fuel = max(0, self.fuel)
    
    def update(self, terrain):
        # Apply friction and gravity
        self.velocity_x *= self.friction
        self.velocity_y += self.gravity
        
        # Speed limit
        if abs(self.velocity_x) > self.max_speed:
            self.velocity_x = self.max_speed if self.velocity_x > 0 else -self.max_speed
        
        # Update position
        self.x += self.velocity_x
        self.y += self.velocity_y
        
        # Terrain collision
        for terrain_block in terrain:
            if self.rect.colliderect(terrain_block.rect):
                # Land on terrain
                if self.velocity_y > 0:
                    self.y = terrain_block.rect.top - self.height
                    self.velocity_y = 0
                    self.angle = terrain_block.angle
        
        # Boundary check
        if self.x < 0:
            self.x = 0
        if self.x > SCREEN_WIDTH - self.width:
            self.x = SCREEN_WIDTH - self.width
        
        # Game over if fallen too low
        if self.y > SCREEN_HEIGHT + 100:
            return False
        
        self.rect.x = int(self.x)
        self.rect.y = int(self.y)
        return True
    
    def draw_rotated(self, surface):
        rotated_image = pygame.transform.rotate(self.image, -self.angle)
        rotated_rect = rotated_image.get_rect(center=self.rect.center)
        surface.blit(rotated_image, rotated_rect)

# Terrain block class
class TerrainBlock(pygame.sprite.Sprite):
    def __init__(self, x, y, width, height, angle=0):
        super().__init__()
        self.width = width
        self.height = height
        self.image = pygame.Surface((width, height))
        self.image.fill(GREEN)
        self.rect = self.image.get_rect()
        self.rect.x = x
        self.rect.y = y
        self.angle = angle
    
    def draw_rotated(self, surface):
        rotated_image = pygame.transform.rotate(self.image, -self.angle)
        rotated_rect = rotated_image.get_rect(center=self.rect.center)
        surface.blit(rotated_image, rotated_rect)

# Coin class
class Coin(pygame.sprite.Sprite):
    def __init__(self, x, y):
        super().__init__()
        self.image = pygame.Surface((15, 15))
        self.image.fill(YELLOW)
        self.rect = self.image.get_rect()
        self.rect.x = x
        self.rect.y = y
    
    def update(self):
        pass

# Generate terrain
def generate_terrain():
    terrain = []
    y = 500
    x = 0
    
    for i in range(50):
        angle = random.uniform(-20, 20)
        block = TerrainBlock(x, y, 100, 30, angle)
        terrain.append(block)
        
        # Calculate next position based on angle
        x += 100
        y_change = 100 * math.tan(math.radians(angle))
        y -= y_change
        y = max(100, min(y, 550))
    
    return terrain

# Sprite groups
terrain_blocks = pygame.sprite.Group(generate_terrain())
coins = pygame.sprite.Group()

# Create player car
car = Car(100, 400)

# Game variables
score = 0
distance = 0
fuel = 100
game_active = True

# Main game loop
running = True
while running:
    clock.tick(FPS)
    
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False
        if event.type == pygame.KEYDOWN:
            if event.key == pygame.K_r and not game_active:
                # Restart game
                car = Car(100, 400)
                terrain_blocks = pygame.sprite.Group(generate_terrain())
                coins = pygame.sprite.Group()
                score = 0
                distance = 0
                game_active = True
    
    if game_active:
        keys = pygame.key.get_pressed()
        car.handle_input(keys)
        
        # Update car
        game_active = car.update(terrain_blocks)
        
        # Track distance
        distance = max(distance, int(car.x / 10))
        
        # Generate coins randomly on terrain
        if random.random() < 0.01:
            terrain_block = random.choice(terrain_blocks.sprites())
            coin = Coin(terrain_block.rect.centerx, terrain_block.rect.top - 30)
            coins.add(coin)
        
        # Check coin collisions
        coin_hits = pygame.sprite.spritecollide(car, coins, True)
        score += len(coin_hits) * 100
        
        # Update coins
        coins.update()
    
    # Draw everything
    screen.fill((135, 206, 235))  # Sky blue
    
    # Draw terrain
    for block in terrain_blocks:
        block.draw_rotated(screen)
    
    # Draw coins
    coins.draw(screen)
    
    # Draw car
    car.draw_rotated(screen)
    
    # Draw UI
    font_large = pygame.font.Font(None, 48)
    font_small = pygame.font.Font(None, 36)
    
    distance_text = font_small.render(f"Distance: {distance}m", True, BLACK)
    score_text = font_small.render(f"Score: {score}", True, BLACK)
    fuel_text = font_small.render(f"Fuel: {int(car.fuel)}%", True, BLACK)
    
    screen.blit(distance_text, (10, 10))
    screen.blit(score_text, (10, 50))
    screen.blit(fuel_text, (10, 90))
    
    if not game_active:
        game_over_text = font_large.render("GAME OVER", True, RED)
        restart_text = font_small.render("Press R to Restart", True, BLACK)
        screen.blit(game_over_text, (SCREEN_WIDTH // 2 - 150, SCREEN_HEIGHT // 2 - 50))
        screen.blit(restart_text, (SCREEN_WIDTH // 2 - 120, SCREEN_HEIGHT // 2 + 20))
    
    pygame.display.flip()

pygame.quit()
