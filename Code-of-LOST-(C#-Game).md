**_Code used for player_**

![player](https://user-images.githubusercontent.com/51890733/62987814-ae964900-be95-11e9-96d4-67819f4b68e3.png)

**Commands/variables:**

bool left, right, up, down;

Rectangle areaSpaceship;

Rectangle areaCollision;

Rectangle areaOxygenInc;

g.DrawImage(player, areaSpaceship);

g.DrawImage(collision, areaCollision);

int x2 = 260, y2 = 350

 Image player = Image.FromFile(Application.StartupPath + @"\player.png");

 Image collision = Image.FromFile(Application.StartupPath + @"\collision.png");

**Left, right, up, and down controls:**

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


       private void FrmDodge_KeyDown(object sender, KeyEventArgs e)
        {
            if (e.KeyData == Keys.Left) { left = true; }
            if (e.KeyData == Keys.Right) { right = true; }
            if (e.KeyData == Keys.Up) { up = true; }
            if (e.KeyData == Keys.Down) { down = true; }

        }

        private void FrmDodge_KeyUp(object sender, KeyEventArgs e)
        {
            if (e.KeyData == Keys.Left) { left = false;}
            if (e.KeyData == Keys.Right) { right = false;}
            if (e.KeyData == Keys.Up) { up = false;}
            if (e.KeyData == Keys.Down) { down = false;}

        }

**Collecting oxygen:**

                if (areaSpaceship.IntersectsWith(areaOxygen))
                {

                    player = Image.FromFile("oxygeninc.png");

                    areaOxygen.X = rand.Next(450);
                    areaOxygen.Y = rand.Next(350);

                    int timeLeft = int.Parse(lblOx.Text);  //getting the last value (the one from the label)
                    timeLeft += 5; //adding 5
                    lblOx.Text = timeLeft.ToString();  //adding it back to the label. 
                }
            
**Asteroid collision:**

            for (int i = 0; i <= 6; i++)
            {
                area[i].Y += planetSpeed[i];
                //if spaceship collides with any planet lose a life and move planet to the top of the panel
                if (area[i].IntersectsWith(areaSpaceship))
                {
                    area[i].Y = -30;
                    lives -= 1; // reduce lives by 1
                                //display the number of lives on the form
                    TxtLives.Text = lives.ToString();

                    player = Image.FromFile("collision.png");
                    heart.Image = Image.FromFile("heartdmg.png");
                    


                    CheckLives();

                }

**_Code used for meteoroid_**

![thumb](https://user-images.githubusercontent.com/51890733/63069412-d60b1580-bf6a-11e9-958a-ca6ffd551900.png)

**Commands/variables:**

Random speed = new Random();

int[] planetSpeed = new int[7];

Rectangle[] area = new Rectangle[7];//area[0] to area[6]

Random rand = new Random();

 g.DrawImage(planet1, area[i]);

 Image[] images = new Image[10];

Image planet1;

**Scoring & player collision:**

        private void TmrPlanet_Tick(object sender, EventArgs e)
        {
            for (int i = 0; i <= 6; i++)
            {
                area[i].Y += planetSpeed[i];
                //if spaceship collides with any planet lose a life and move planet to the top of the panel
                if (area[i].IntersectsWith(areaSpaceship))
                {
                    area[i].Y = -30;
                    lives -= 1; // reduce lives by 1
                                //display the number of lives on the form
                    TxtLives.Text = lives.ToString();

                    player = Image.FromFile("collision.png");
                    heart.Image = Image.FromFile("heartdmg.png");
                    


                    CheckLives();

                }

                if (area[i].Y > PnlGame.Height)
                {
                    area[i].Y = 20;
                    score += 1; // add 1 to score
                    LblScore1.Text = score.ToString();//display score on the form 
                    LblScore1.ForeColor = Color.Green;
                }

**Random speed:**

            for (int i = 0; i < 7; i++)
            {
                area[i] = new Rectangle(x + 70 * i, y, 30, 30);
                planetSpeed[i] = speed.Next(5, 10); //each planet has a random speed
            }

**_Code used for oxygen_**

![oxygen](https://user-images.githubusercontent.com/51890733/63069330-917f7a00-bf6a-11e9-9d9b-822837139507.png)

**Commands/variables:**

Rectangle areaOxygen = new Rectangle(0, 0, 35, 45);

g.DrawImage(oxygen1, areaOxygen);

Image oxygen = Image.FromFile(Application.StartupPath + @"\oxygen1.gif");

Image[] images1 = new Image[10];

**Contact with player:**

                if (areaSpaceship.IntersectsWith(areaOxygen))
                {

                    player = Image.FromFile("oxygeninc.png");

                    areaOxygen.X = rand.Next(450);
                    areaOxygen.Y = rand.Next(350);

                    int timeLeft = int.Parse(lblOx.Text);  //getting the last value (the one from the label)
                    timeLeft += 5; //adding 5
                    lblOx.Text = timeLeft.ToString();  //adding it back to the label. 
                }
       
**_Code used for animations (arrays)_**

![oxygengif](https://user-images.githubusercontent.com/51890733/63069703-1ae37c00-bf6c-11e9-9d94-5e0a8c676db5.gif)     

![Webp net-gifmaker (3)](https://user-images.githubusercontent.com/51890733/63069867-fdfb7880-bf6c-11e9-8716-bef7689d894f.gif)

**Commands/variables:**

Rectangle[] area = new Rectangle[7];//area[0] to area[6]

Image[] images = new Image[10];

Image[] images1 = new Image[10];

int count;

Image planet1;

Image oxygen1;


**Drawing graphics under array:**

            for (int i = 0; i <= 6; i++)
            { 
                g.DrawImage(planet1, area[i]);
                g.DrawImage(oxygen1, areaOxygen);


            }

**Timer for animation cycling:**

        private void TmrAnim_Tick(object sender, EventArgs e)
        {
            //we cycle through each element of the images array creating the animation
            planet1 = images[count];
            count++;
            if (count > 9)
                count = 1;

            oxygen1 = images1[count];
            count++;
            if (count > 9)
                count = 1;

            Invalidate();

**Assigning gifs to corros arrays:**

            for (int i = 1; i <= 9; i++)
            {
                images[i] = Image.FromFile(Application.StartupPath + @"\planet" + i.ToString() + ".gif");
            }
            planet1 = images[1];

            for (int i = 1; i <= 9; i++)
            {
                images1[i] = Image.FromFile(Application.StartupPath + @"\oxygen" + i.ToString() + ".gif");
            }
            oxygen1 = images1[1];