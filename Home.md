using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace MortgageApplication
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {

        }

        private void label2_Click(object sender, EventArgs e)
        {

        }

        private void button1_Click(object sender, EventArgs e)
        {
            try
            {
                if (int.Parse(textBox2.Text) >= 300 && int.Parse(textBox2.Text) <= 850)

                {
                    if (int.Parse(textBox2.Text) >= 650)
                    {
                        label4.Text = ("You are approved!");
                        label4.Visible = true;
                    }
                    else
                    {
                        label4.Text = (textBox1.Text + ", get your credit up!");
                        label4.Visible = true;
                    }
                }
                else
                {
                    throw (new ArgumentException("This is not a valid credit score"));
                }
            }
            catch (ArgumentException a)
            {

                label4.Text = a.Message;
                label4.Visible = true;


            }

        }
    }
}

