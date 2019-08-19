**Code used for player**

![player](https://user-images.githubusercontent.com/51890733/62987814-ae964900-be95-11e9-96d4-67819f4b68e3.png)

_Commands/variables:_

bool left, right, up, down;

Rectangle areaSpaceship;

Rectangle areaCollision;

Rectangle areaOxygenInc;

g.DrawImage(player, areaSpaceship);

g.DrawImage(collision, areaCollision);

int x2 = 260, y2 = 350

 Image player = Image.FromFile(Application.StartupPath + @"\player.png");

 Image collision = Image.FromFile(Application.StartupPath + @"\collision.png");

_Left, right, up, and down controls:_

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

_Collecting oxygen:_

                if (areaSpaceship.IntersectsWith(areaOxygen))
                {

                    player = Image.FromFile("oxygeninc.png");

                    areaOxygen.X = rand.Next(450);
                    areaOxygen.Y = rand.Next(350);

                    int timeLeft = int.Parse(lblOx.Text);  //getting the last value (the one from the label)
                    timeLeft += 5; //adding 5
                    lblOx.Text = timeLeft.ToString();  //adding it back to the label. 
                }
            
_Asteroid collision:_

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

**Code used for meteoroid**

![thumb](https://user-images.githubusercontent.com/51890733/63069412-d60b1580-bf6a-11e9-958a-ca6ffd551900.png)

_Commands/variables:_

Random speed = new Random();

int[] planetSpeed = new int[7];

Rectangle[] area = new Rectangle[7];//area[0] to area[6]

Random rand = new Random();

 g.DrawImage(planet1, area[i]);

 Image[] images = new Image[10];

Image planet1;

_Scoring & player collision:_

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

_Random speed:_

            for (int i = 0; i < 7; i++)
            {
                area[i] = new Rectangle(x + 70 * i, y, 30, 30);
                planetSpeed[i] = speed.Next(5, 10); //each planet has a random speed
            }

**Code used for oxygen**

![oxygen](https://user-images.githubusercontent.com/51890733/63069330-917f7a00-bf6a-11e9-9d9b-822837139507.png)

_Commands/variables:_

Rectangle areaOxygen = new Rectangle(0, 0, 35, 45);

g.DrawImage(oxygen1, areaOxygen);

Image oxygen = Image.FromFile(Application.StartupPath + @"\oxygen1.gif");

Image[] images1 = new Image[10];

_Contact with player:_

                if (areaSpaceship.IntersectsWith(areaOxygen))
                {

                    player = Image.FromFile("oxygeninc.png");

                    areaOxygen.X = rand.Next(450);
                    areaOxygen.Y = rand.Next(350);

                    int timeLeft = int.Parse(lblOx.Text);  //getting the last value (the one from the label)
                    timeLeft += 5; //adding 5
                    lblOx.Text = timeLeft.ToString();  //adding it back to the label. 
                }
       
**Code used for animations (arrays)**

![oxygengif](https://user-images.githubusercontent.com/51890733/63069703-1ae37c00-bf6c-11e9-9d94-5e0a8c676db5.gif)     

![Webp net-gifmaker (3)](https://user-images.githubusercontent.com/51890733/63069867-fdfb7880-bf6c-11e9-8716-bef7689d894f.gif)

_Commands/variables:_

Rectangle[] area = new Rectangle[7];//area[0] to area[6]

Image[] images = new Image[10];

Image[] images1 = new Image[10];

int count;

Image planet1;

Image oxygen1;


_Drawing graphics under array:_

            for (int i = 0; i <= 6; i++)
            { 
                g.DrawImage(planet1, area[i]);
                g.DrawImage(oxygen1, areaOxygen);


            }

_Timer for animation cycling:_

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

_Assigning gifs to corros arrays:_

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

**Code used for play/pause menu strip**

![ss](https://user-images.githubusercontent.com/51890733/63230410-50d07b00-c260-11e9-95e9-13681bea5424.PNG)

_Play (Start):_

        private void MnuStart_Click(object sender, EventArgs e)
        {
            score = 0; //when game starts set the score to 0
            LblScore1.Text = score.ToString(); //display the score on the form
            TmrPlanet.Enabled = true; //start the timer to move the planets
            TmrShip.Enabled = true; //start the timer to move the spaceship
            TmrAnim.Enabled = true;//start the timer to animate the planets
            lblOx.Text = "10"; //start from 10 seconds
            TmrOx.Start();
            title.Visible = false; //hide title card when play is clicked
            title.Visible = false; //hide title card when play is clicked
            pressplay.Visible = false; //hide title card when play is clicked
            titlesmall.Visible = true; //show small title card when play is clicked
            heart.Visible = true;
            TxtLives.Visible = true;
            LblScore1.Visible = true;
            label4.Visible = true;
            circle.Visible = true;
            lblOx.Visible = true;
            label2.Visible = true;

_Pause (Stop):_

        private void MnuStop_Click(object sender, EventArgs e)
        {
            TmrShip.Enabled = false;
            TmrPlanet.Enabled = false;
            TmrOx.Stop();

        }

**Code used for lives**

![lives](https://user-images.githubusercontent.com/51890733/63230492-7b6f0380-c261-11e9-8fe1-1dcf07194767.PNG)

_Commands/variables:_

 int lives = 5;

_End game if no lives left:_

       private void CheckLives()
        {
            if (lives == 0)
            {
                TmrPlanet.Enabled = false;
                TmrShip.Enabled = false;
                TmrOx.Enabled = false;
                MessageBox.Show("Game Over \n \n Body of Astronaut #237 found in the emptiness of space. \n Cause of death: Severe meteoroid collision.");

            }
        }

_Change heart graphic to red to communicate loss of life to end user:_

heart.Image = Image.FromFile("heartdmg.png");

**Code used for name text box**

![name](https://user-images.githubusercontent.com/51890733/63230589-bf163d00-c262-11e9-8136-fb3e6ee5fd96.PNG)

_Commands/variables:_

string context = TxtName.Text;

bool isletter = true;

_To check and display letters entered, to cancel letter loop if characters are attempted to be entered, to refocus on text box when loop is canceled, and to enable "play" menu strip button when letters are entered:_

        private void TxtName_TextChanged(object sender, EventArgs e)
        {   string context = TxtName.Text;
            bool isletter = true;
            //for loop checks for letters as characters are entered
            for (int i = 0; i < context.Length; i++)
            {
                if (!char.IsLetter(context[i]))// if current character not a letter
                {
                    isletter = false;//make isletter false
                    break; // exit the for loop
                }

            }

            // if not a letter clear the textbox and focus on it
            // to enter name again
            if (isletter == false)
            {
                TxtName.Clear();
                TxtName.Focus();
            }
            else
            {
                MnuStart.Enabled = true;
            }

        }

**Code used for score**

![score](https://user-images.githubusercontent.com/51890733/63230690-4dd78980-c264-11e9-8b93-a7cd7ddea630.PNG)

_Commands/variables:_

int score = 0;

_Adding point to label if meteoroid passes the visible panel and changing text colour to green to communicate increase in score to end user:_

                if (area[i].Y > PnlGame.Height)
                {
                    area[i].Y = 20;
                    score += 1; // add 1 to score
                    LblScore1.Text = score.ToString();//display score on the form 
                    LblScore1.ForeColor = Color.Green;
                }

**Code used for oxygen metre**

![oxygenlabel](https://user-images.githubusercontent.com/51890733/63230763-4b296400-c265-11e9-8fcf-b3332f8c620e.PNG)

_Commands/variables:_

Image oxygen = Image.FromFile(Application.StartupPath + @"\oxygen1.gif");

lblOx.Text = "10"; //start from 10 seconds

_Timer for oxygen metre, removing one value for each interval and adding back it back to the label, making text colour red if label goes below "5" to communicate the low amount of oxygen left to end user, and ending the game if label reads as "0":_

        private void TmrOx_Tick(object sender, EventArgs e)

        {
            int timeLeft = int.Parse(lblOx.Text);  //getting the last value (the one from the label)
            timeLeft -= 1; //subtracting 1
            lblOx.Text = timeLeft.ToString();  //adding it back to the label. 

            if (int.Parse(lblOx.Text) == 5)
            {
                lblOx.ForeColor = Color.Red;
            }
            if (int.Parse(lblOx.Text) == 4)
            {
                lblOx.ForeColor = Color.Red;
            }
            if (int.Parse(lblOx.Text) == 3)
            {
                lblOx.ForeColor = Color.Red;
            }
            if (int.Parse(lblOx.Text) == 2)
            {
                lblOx.ForeColor = Color.Red;
            }
            if (int.Parse(lblOx.Text) == 1)
            {
                lblOx.ForeColor = Color.Red;
            }
            if (int.Parse(lblOx.Text) == 0)  //if the countdown reaches '0', we stop it
            {
                TmrOx.Stop();
                TmrPlanet.Enabled = false;
                TmrShip.Enabled = false;
                MessageBox.Show("Game Over \n \n Body of Astronaut #237 found in the emptiness of space. \n Cause of death: Suffocation. ");
            }

_Adding a value of "5" when player makes contact with oxygen:_

                    int timeLeft = int.Parse(lblOx.Text);  //getting the last value (the one from the label)
                    timeLeft += 5; //adding 5
                    lblOx.Text = timeLeft.ToString();  //adding it back to the label. 