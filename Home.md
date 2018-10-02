Welcome to the GraphicsLabTask wiki!
18/09/2018 Computer Graphics Lab1
1111111111111111111111.


#include <GL/gl.h>
#include <GL/glut.h>
void myDisplay()
{
glClear (GL_COLOR_BUFFER_BIT);
glColor3f (1.0, 0.5, 0.0);
//glPointSize(5.0);
glBegin(GL_TRIANGLES);
glVertex2i(100, 50);
glVertex2i(180, 50);
glVertex2i(140, 150);
glEnd();
glFlush ();

}

void myDisplay1(){
glClear (GL_COLOR_BUFFER_BIT);
glColor3f (1.0, 0.5, 0.0);
glBegin(GL_POLYGON);
glVertex2i(200, 130);
glVertex2i(250, 130);
glVertex2i(250, 180);
glVertex2i(200, 180);
glEnd();
glFlush ();
}
void myInit ()
{
glClearColor(.45, .75, .75 ,0.0);
glMatrixMode(GL_MODELVIEW);
glLoadIdentity();
gluOrtho2D(0.0, 640.0, 0.0, 480.0);
}

main(int argc, char** argv)
{
glutInit(&argc, argv);
glutInitDisplayMode (GLUT_SINGLE | GLUT_RGB);
glutInitWindowSize (640, 480);
glutInitWindowPosition (200, 150);
glutCreateWindow ("Hello World");
glutDisplayFunc(myDisplay);
myInit();
glutInitWindowSize(640, 480);
glutInitWindowPosition(400, 600);
glutCreateWindow ("Window2");
glutDisplayFunc(myDisplay);
glutDisplayFunc(myDisplay1);
myInit();
glutMainLoop();
}


22222222222222222222222222.


#include <GL/gl.h>
#include <GL/glut.h>
void myDisplay()
{
glClear (GL_COLOR_BUFFER_BIT);
glColor3f (1.0, 0.5, 0.0);
//glPointSize(5.0);
glBegin(GL_TRIANGLES);
glVertex2i(100, 50);
glVertex2i(180, 50);
glVertex2i(140, 150);
glEnd();

glBegin(GL_POLYGON);
glVertex2i(200, 130);
glVertex2i(250, 130);
glVertex2i(250, 180);
glVertex2i(200, 180);
glEnd();

glFlush ();

}
void myInit ()
{
glClearColor(.45, .75, .75 ,0.0);
glMatrixMode(GL_MODELVIEW);
glLoadIdentity();
gluOrtho2D(0.0, 640.0, 0.0, 480.0);
}

main(int argc, char** argv)
{
glutInit(&argc, argv);
glutInitDisplayMode (GLUT_SINGLE | GLUT_RGB);
glutInitWindowSize (640, 480);
glutInitWindowPosition (200, 150);
glutCreateWindow ("Hello World");
glutDisplayFunc(myDisplay);
myInit();
glutMainLoop();
}

444444444444444444444444444444.

#include <GL/gl.h>
#include <GL/glut.h>
void myDisplay()
{
glClear (GL_COLOR_BUFFER_BIT);
glColor3f (1.0, 0.5, 0.0);
//glPointSize(5.0);
glBegin(GL_TRIANGLES);
glVertex2i(100, 50);
glVertex2i(180, 50);
glVertex2i(140, 150);
glEnd();

glBegin(GL_POLYGON);
glVertex2i(200, 130);
glVertex2i(250, 130);
glVertex2i(250, 180);
glVertex2i(200, 180);
glEnd();

glFlush ();

}
void myInit ()
{
glClearColor(.45, .75, .75 ,0.0);
glMatrixMode(GL_MODELVIEW);
glLoadIdentity();
gluOrtho2D(0.0, 640.0, 0.0, 480.0);
}

main(int argc, char** argv)
{
glutInit(&argc, argv);
glutInitDisplayMode (GLUT_SINGLE | GLUT_RGB);
glutInitWindowSize (1024, 768);
glutInitWindowPosition (200, 150);
glutCreateWindow ("Hello World");
glutDisplayFunc(myDisplay);
myInit();
glutMainLoop();
}

55555555555555555555555555.


#include <GL/gl.h>
#include <GL/glut.h>
void myDisplay()
{
glClear (GL_COLOR_BUFFER_BIT);
glColor3f (1.0, 0.5, 0.0);
//glPointSize(5.0);
glBegin(GL_TRIANGLES);
glVertex2i(100, 50);
glVertex2i(180, 50);
glVertex2i(140, 150);
glEnd();

glBegin(GL_POLYGON);
glVertex2i(200, 130);
glVertex2i(250, 130);
glVertex2i(250, 180);
glVertex2i(200, 180);
glEnd();

glFlush ();

}
void myInit ()
{
glClearColor(.45, .75, .75 ,0.0);
glMatrixMode(GL_MODELVIEW);
glLoadIdentity();
gluOrtho2D(0.0, 640.0, 0.0, 480.0);
}

main(int argc, char** argv)
{
glutInit(&argc, argv);
glutInitDisplayMode (GLUT_SINGLE | GLUT_RGB);
glutInitWindowSize (1024, 768);
glutInitWindowPosition (0, 0);
glutCreateWindow ("Hello World");
glutDisplayFunc(myDisplay);
myInit();
glutMainLoop();
}


33333333333333333.

#include <GL/gl.h>
#include <GL/glut.h>
void myDisplay()
{
glClear (GL_COLOR_BUFFER_BIT);
glColor3f (.0, 1.0, 0.0);
//glPointSize(5.0);

   /*main body*/

glBegin(GL_POLYGON);
glVertex2i(200, 130);
glVertex2i(300, 130);
glVertex2i(350, 180);
glVertex2i(150, 180);
glEnd();


   /*first piller*/

glBegin(GL_POLYGON);
glClear (GL_COLOR_BUFFER_BIT);
glColor3f (1.0, 1.0, 1.0);
glVertex2i(180, 180);
glVertex2i(200, 180);
glVertex2i(200, 230);
glVertex2i(180, 230);
glEnd();

   /*second piller*/

glBegin(GL_POLYGON);

glVertex2i(230, 180);
glVertex2i(270, 180);
glVertex2i(270, 250);
glVertex2i(230, 250);
glEnd();

    /*third piller*/

glBegin(GL_POLYGON);

glVertex2i(300, 180);
glVertex2i(320, 180);
glVertex2i(320, 230);
glVertex2i(300, 230);
glEnd();


    /*Smoke*/
glBegin(GL_POLYGON);
glClear (GL_COLOR_BUFFER_BIT);
glColor3f (.0, .0, .0);
  /*first smoke*/
glVertex2i(187, 240);
glVertex2i(193, 240);
glVertex2i(193, 246);
glVertex2i(187, 246);
glEnd();

glBegin(GL_POLYGON);
glVertex2i(199, 255);
glVertex2i(205, 255);
glVertex2i(205, 261);
glVertex2i(199, 261);
glEnd();

glBegin(GL_POLYGON);
glVertex2i(211, 270);
glVertex2i(217, 270);
glVertex2i(217, 276);
glVertex2i(211, 276);
glEnd();


    /*Middle smoke*/
glBegin(GL_POLYGON);
glVertex2i(245, 260);
glVertex2i(255, 260);
glVertex2i(255, 270);
glVertex2i(245, 270);
glEnd();

glBegin(GL_POLYGON);
glVertex2i(265, 280);
glVertex2i(275, 280);
glVertex2i(275, 290);
glVertex2i(265, 290);
glEnd();


glBegin(GL_POLYGON);
glVertex2i(285, 300);
glVertex2i(295, 300);
glVertex2i(295, 310);
glVertex2i(285, 310);
glEnd();


 /*third smoke*/


glBegin(GL_POLYGON);
glVertex2i(307, 240);
glVertex2i(313, 240);
glVertex2i(313, 246);
glVertex2i(307, 246);
glEnd();


glBegin(GL_POLYGON);
glVertex2i(319, 255);
glVertex2i(325, 255);
glVertex2i(325, 261);
glVertex2i(319, 261);
glEnd();


glBegin(GL_POLYGON);
glVertex2i(331, 270);
glVertex2i(337, 270);
glVertex2i(337, 276);
glVertex2i(331, 276);
glEnd();


glFlush ();

}
void myInit ()
{
glClearColor(.45, .75, .75 ,0.0);
glMatrixMode(GL_MODELVIEW);
glLoadIdentity();
gluOrtho2D(0.0, 640.0, 0.0, 480.0);
}

main(int argc, char** argv)
{
glutInit(&argc, argv);
glutInitDisplayMode (GLUT_SINGLE | GLUT_RGB);
glutInitWindowSize (1024, 768);
glutInitWindowPosition (0, 0);
glutCreateWindow ("Hello World");
glutDisplayFunc(myDisplay);
myInit();
glutMainLoop();
}




01/10/2018

LAB Assignment

#include <stdio.h>
#include <GL/gl.h>
#include <GL/glut.h>

void myDisplay(void)
{
glClear (GL_COLOR_BUFFER_BIT);
glColor3f (0.0, 0.0, 0.0);
glPointSize(2.0);



               /*Outer Layer*/

            glBegin(GL_POLYGON);
            glVertex2i(80,20);
            glVertex2i(250,20);
            glVertex2i(320,90);
            glVertex2i(320,160);
            glVertex2i(250,230);
            glVertex2i(80,230);
            glVertex2i(10,160);
            glVertex2i(10,90);
            glEnd();

                /*Outer Black Layer End*/

            /*Back backGround Body*/
            glBegin(GL_POLYGON);
            glColor3f (1.0, 1.0, 0.0);
            glVertex2i(80,30);
            glVertex2i(250,30);
            glVertex2i(310,90);
            glVertex2i(310,160);
            glVertex2i(250,220);
            glVertex2i(80,220);
            glVertex2i(20,160);
            glVertex2i(20,90);
            glVertex2i(80,40);
            glEnd();


            /*Middle Body Black Rectangle*/
            glBegin(GL_POLYGON);
            glColor3f (.0,.0,.0);
            glVertex2i(30,100);
            glVertex2i(300,100);
            glVertex2i(300,150);
            glVertex2i(30,150);
            glEnd();


               /*UPPER MIDDLE*/

            glBegin(GL_QUADS);
            glColor3f(.0,.0,.0);
            glVertex2i(140,150);
            glVertex2i(190,150);
            glVertex2i(190,200);
            glVertex2i(140,200);
            glEnd();

            glBegin(GL_QUADS);
            glColor3f(.0,.0,.0);
            glVertex2i(130,150);
            glVertex2i(140,150);
            glVertex2i(140,160);
            glVertex2i(130,160);
            glEnd();


            glBegin(GL_QUADS);
            glColor3f(.0,.0,.0);
            glVertex2i(190,150);
            glVertex2i(200,150);
            glVertex2i(200,160);
            glVertex2i(190,160);

            glVertex2i(140,200);
            glVertex2i(150,200);
            glVertex2i(150,210);
            glVertex2i(140,210);

            glVertex2i(180,200);
            glVertex2i(190,200);
            glVertex2i(190,210);
            glVertex2i(180,210);
            glEnd();
                /*Upper Middle End*/

            /*Upper part left and right side*/

            glBegin(GL_QUADS);
            glColor3f (.0,.0,.0);
            glVertex2i(40,150);
            glVertex2i(110,150);
            glVertex2i(110,160);
            glVertex2i(40,160);
            glVertex2i(50,160);
            glVertex2i(100,160);
            glVertex2i(100,170);
            glVertex2i(50,170);
            glVertex2i(60,170);     //Upper Left side
            glVertex2i(100,170);
            glVertex2i(100,180);
            glVertex2i(60,180);
            glVertex2i(70,180);
            glVertex2i(100,180);
            glVertex2i(100,190);
            glVertex2i(70,190);
            glVertex2i(80,190);
            glVertex2i(110,190);
            glVertex2i(110,200);
            glVertex2i(80,200);

            glVertex2i(220,150);
            glVertex2i(290,150);
            glVertex2i(290,160);
            glVertex2i(220,160);
            glVertex2i(230,160);
            glVertex2i(280,160);
            glVertex2i(280,170);
            glVertex2i(230,170);
            glVertex2i(230,170);
            glVertex2i(270,170);
            glVertex2i(270,180);      //Upper right side
            glVertex2i(230,180);
            glVertex2i(230,180);
            glVertex2i(260,180);
            glVertex2i(260,190);
            glVertex2i(230,190);
            glVertex2i(220,190);
            glVertex2i(250,190);
            glVertex2i(250,200);
            glVertex2i(220,200);

            glEnd();


            /*Lower Part*/

            glBegin(GL_QUADS);
            glColor3f(.0,.0,.0);
            glVertex2i(40,90);
            glVertex2i(290,90);
            glVertex2i(290,100);
            glVertex2i(40,100);   //Common lower two lines
            glVertex2i(50,80);
            glVertex2i(280,80);
            glVertex2i(280,90);
            glVertex2i(50,90);

            glVertex2i(60,70);
            glVertex2i(130,70);
            glVertex2i(130,80);
            glVertex2i(60,80);
            glVertex2i(70,60);
            glVertex2i(120,60);
            glVertex2i(120,70);
            glVertex2i(70,70);
            glVertex2i(80,50);   //Lower left
            glVertex2i(110,50);
            glVertex2i(110,60);
            glVertex2i(80,60);
            glVertex2i(100,40);
            glVertex2i(110,40);
            glVertex2i(110,50);
            glVertex2i(100,50);


            glVertex2i(140,70);
            glVertex2i(190,70);
            glVertex2i(190,80);
            glVertex2i(140,80);
            glVertex2i(150,50);
            glVertex2i(180,50);     //Lower Middle
            glVertex2i(180,70);
            glVertex2i(150,70);
            glVertex2i(160,40);
            glVertex2i(170,40);
            glVertex2i(170,50);
            glVertex2i(160,50);


            glVertex2i(200,70);
            glVertex2i(270,70);
            glVertex2i(270,80);
            glVertex2i(200,80);
            glVertex2i(210,60);
            glVertex2i(260,60);
            glVertex2i(260,70);
            glVertex2i(210,70);
            glVertex2i(220,50);     //Lower Right
            glVertex2i(250,50);
            glVertex2i(250,60);
            glVertex2i(220,60);
            glVertex2i(220,40);
            glVertex2i(230,40);
            glVertex2i(230,50);
            glVertex2i(220,50);
            glEnd();











glFlush ();

}
void myInit (void)
{
glClearColor(1.0, 1.0, 1.0, 0.0);
glColor3f(0.0f, 0.0f, 0.0f);
glPointSize(4.0);
glMatrixMode(GL_PROJECTION);
glLoadIdentity();
gluOrtho2D(0.0, 640.0, 0.0, 480.0);
}

int main(int argc, char** argv)
{
glutInit(&argc, argv);
glutInitDisplayMode (GLUT_SINGLE | GLUT_RGB);
glutInitWindowSize (640, 480);
glutInitWindowPosition (100, 150);
glutCreateWindow ("my first attempt");
glutDisplayFunc(myDisplay);
myInit ();
glutMainLoop();
}

