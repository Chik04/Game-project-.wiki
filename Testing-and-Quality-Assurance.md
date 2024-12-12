# Testing and Quality Assurance  

## Testing Methods  
1. **Unit Testing:**  
   We Verified the individual mechanics, such as character movement, item collection for health and potions, and the fireball technique.  

## Test Cases  
| Feature            | Expected Result              | Actual Result                | Status |
|---------------------|------------------------------|------------------------------|--------|
| Health System       | Decreases when hit and hits traps         | Works as expected            | Pass   |
| Enemy AI            | Attacks when in range        | the fire doesn't always work              | Fail   |

## Bug Log  
| Bug Description                  | Resolution         |
|----------------------------------|--------------------|
| Collision detection on walls     | Adjusted hitboxes  |
| not respawning after death       | code fixed         |
| game crashes Becuase the files were to big | save the game all the time |
| player phasing through walls     | made object ridged |