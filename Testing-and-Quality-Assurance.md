# Testing and Quality Assurance  

## Testing Methods  
1. **Unit Testing:**  
   - Verify individual mechanics like character movement and item collection.  
2. **Black-Box Testing:**  
   - Test gameplay features without looking at the underlying code.  

## Test Cases  
| Feature            | Expected Result              | Actual Result                | Status |
|---------------------|------------------------------|------------------------------|--------|
| Health System       | Decreases when hit           | Works as expected            | Pass   |
| Enemy AI            | Attacks when in range        | Fires too often              | Fail   |

## Bug Log  
| Bug Description                  | Resolution         |
|----------------------------------|--------------------|
| Collision detection on walls     | Adjusted hitboxes  |
| Lava rising too quickly          | Reduced speed      |
