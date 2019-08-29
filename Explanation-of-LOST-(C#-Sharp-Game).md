![postersmall](https://user-images.githubusercontent.com/51890733/63304435-1ede1800-c337-11e9-8801-a8fdb024e175.png)

_"Space is scary. You, Astronaut #237, awake without your ship and your oxygen levels are rapidly depleting. Stay alive for as long as you can."_

![Capture](https://user-images.githubusercontent.com/51890733/63304815-7f218980-c338-11e9-9fac-fb01c70d4fdf.PNG)

**The game:**

LOST is a game that forces the player to constantly move around the screen in order to stay alive, all while a barrage of meteoroids create dangerous obstacles for the player to overcome. Your oxygen levels are constantly depleting, in order to stay afloat you need to collect oxygen, every second counts. This oxygen mechanic creates tense moments for the end user while playing and doesn't allow you to stay in one place for too long in favour of fast paced gameplay. 

**Suitability:**

I have ensured the game is suitable for my chosen target audience, that being year 11 students. This is because the pixel art design is simple yet stimulating for the end user and the space theme could be relatively interesting and appropriate to the audience. The gameplay is very simple yet requires strong attention to succeed which is appropriate for my target audience.

**Intellectual property:**

Images are taken from pixelartmaker.com and artstation.com, both are open source/copyright free sites (in most cases) for pixel art sprites and art. 

I have also given credit to all images and sprites used in the GitHub readme.

**Aesthetic**

There is a consistent pixel art aesthetic (most images are taken from pixelartmaker.com, an open source/copyright free site) for visual appeal.

For aesthetic and usability purposes, the form UI is designed to accessibly communicate to the end user what variables (health, oxygen, score) are important to the game without too much visual clutter.

I have created a gif array loop for the asteroid gifs and oxygen gifs for more visually stimulating/engaging graphics.

To visually communicate to the end user a positive or negative interaction, e.g, collecting oxygen or colliding with an asteroid, I have created two graphics that will highlight the player with a red or green overlay when these instances occur.



**Functionality:**

Functionally, I have given the player full directional controls rather than the linear left and right controls of our practice games. I did this by adding two blocks of code and additions to the bool:

        private void TmrShip_Tick(object sender, EventArgs e)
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

_bool left, right, up, down;_

To avoid glitchy and irritating panel flickering, I've added a segment of code that avoids this issue:

            PnlGame.Invalidate();
            typeof(Panel).InvokeMember("DoubleBuffered", BindingFlags.SetProperty | BindingFlags.Instance | BindingFlags.NonPublic, null, PnlGame, new object[] { true });

