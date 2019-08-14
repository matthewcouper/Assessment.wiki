**Code used for player:**

![player](https://user-images.githubusercontent.com/51890733/62987814-ae964900-be95-11e9-96d4-67819f4b68e3.png)


_Left, right, up, and down controls_

        {
            if (left) // if left arrow pressed
            {
                if (areaSpaceship.X < 10) //check to see if spaceship within 10 of left side
                {
                    areaSpaceship.X = 10; //if it is < 10 away "bounce" it (set position at 10)
                }
                else
                {
                    areaSpaceship.X -= 7; //else move 5 to the left
                }
            }

            if (right) // if right arrow key pressed
            {
                if (areaSpaceship.X > PnlGame.Width - 40)// is spaceship within 40 of right side
                {
                    areaSpaceship.X = PnlGame.Width - 40;
                }
                else
                {
                    areaSpaceship.X += 7;
                }
            }

            if (up) // if up arrow pressed
            {
                if (areaSpaceship.Y < 10) //check to see if spaceship within 10 of left side
                {
                    areaSpaceship.Y = 10; //if it is < 10 away "bounce" it (set position at 10)
                }
                else
                {
                    areaSpaceship.Y -= 7; //else move 5 to the left
                }
            }

                if (down) //if down arrow pressed
                {
                    if (areaSpaceship.Y < 10) //check to see if spaceship within 10 of left side
                    {
                        areaSpaceship.Y = 10; //if it is < 10 away "bounce" it (set position at 10)
                    }
                    else
                    {
                        areaSpaceship.Y += 7; //else move 5 to the left
                    }
                }
