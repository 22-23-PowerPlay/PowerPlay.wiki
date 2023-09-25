****<b style="font-weight:normal;" id="docs-internal-guid-89bcecc8-7fff-3396-aae8-bb6315e8c078"><p dir="ltr" style="line-height:1.38;text-align: center;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:15pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Programming a Mecanum Drivetrain</span></p><br /><p dir="ltr" style="line-height:1.38;text-indent: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The </span><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">mecanum drive</span><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> is one of the most common drivetrains used in FTC. The main reason for this is that the mecanum drive opens up a wide variety of movement allowing for speed and efficiency. </span><span style="font-size:10.5pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Mecanum wheels allow the robot to move forward, backward, left, and right, but also adds a movement called strafe, where the robot can 'slide' to the side. </span><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">This movement to the side is called </span><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">strafing</span><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">. </span><a href="https://www.youtube.com/watch?v=pP8ajNMx84k" style="text-decoration:none;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Here</span></a><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> is an example of the strafing movement.</span></p><p dir="ltr" style="line-height:1.38;text-indent: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Before we get further into the tutorial it is important to know the programming language </span><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Java</span><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">. </span><a href="https://www.youtube.com/watch?v=eIrMbAQSU34" style="text-decoration:none;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Here</span></a><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> is a short course on the language. If you decide not to use Java, FTC also allows block coding. This tutorial will use Java, but if you choose to use blocks I still recommend reading the tutorial to learn the concepts of programming a mecanum drivetrain. Also, in this tutorial, we will use the Android Studio software to code. This </span><a href="https://www.firstinspires.org/sites/default/files/uploads/resource_library/ftc/android-studio-guide.pdf" style="text-decoration:none;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">article</span></a><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> will walk you through installation and how to use Android Studio. I highly recommend using Android Studios, but if you are unable to you can use a web-based version of it called </span><a href="https://www.firstinspires.org/sites/default/files/uploads/resource_library/ftc/onbot-java-guide.pdf" style="text-decoration:none;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">OnBotJava</span></a><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:13pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Engineering and Placement of The Mecanum Wheels</span></p><p dir="ltr" style="line-height:1.38;text-indent: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The mecanum drive allows the robot to move in any direction due to the engineering of the mecanum wheels. The mecanum wheels have their rollers at a </span><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">45-degree angle</span><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> from the wheel. Because of this, when the mecanum wheels drive on the ground, the force created is 45 degrees from the wheel. With this feature, the robot can be moved in almost any direction. </span><a href="https://www.youtube.com/watch?v=noqBUEgyQ8A" style="text-decoration:none;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Great video on the engineering of mecanum wheels and how their special movement is achieved.</span></a><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> However, in order to get the best results, the wheels must also be positioned properly. The wheels should be placed on the robot such that the rollers of the wheels form an X when looking at the robot from above. The image to the right shows the &ldquo;X&rdquo; formed by the wheels. The image also shows that the force produced by the mecanum wheel is diagonal because its rollers are angled at 45 degrees. Splitting up the diagonal force we can see the Y component (vertical orange arrows) and the X component (horizontal blue arrow). We will be exploring these components in detail later on.</span><span style="border:none;display:inline-block;overflow:hidden;width:278px;height:261px;"><img src="https://lh6.googleusercontent.com/PVZE3gzv0C4_pd0dlfhFXNmRqVQI2_PIqxTyIW9SNrew9ejGRdx3wGt9TUbRhnJK2TQg6vA_VWFk_01xvpJ0qoZ4mbjdIqE_p18p0IgeKQ10qAmWeA5F2gNaWIKF9DvuQeIOn0w4Lsvs0sdTjtxe3YEczvEd2swi9d0AARHBRxe7JxUOKXceRu3Z7MnS6Q" width="285.3157894736842" height="261" style="margin-left:-7.31578947368421px;margin-top:0px;" /></span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:13pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Robot-Centric VS Field-Centric&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The two ways of programming a drivetrain are robot-centric and field-centric. In a </span><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">robot-centric </span><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">drivetrain, the robot moves relative to itself. For example, if the driver were to push forward on the controller the robot would go in the direction where its front face is pointing. On the other hand, a </span><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">field-centric</span><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> drivetrain will move the robot relative to the field. In this case, if the driver were to push forward on the controller the robot would go in the direction of the field&rsquo;s front face. The robot-centric drivetrain is easier to code and great for beginners. However, the driver must know at all times where the front face of the robot is. Both the robot-centric and the field-centric drive train have their advantages and the choice between the two is highly based on driver preference.&nbsp;&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:13pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The Logic of Forces in Mecanum Drive&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">To move the robot in the desired direction we must move each mecanum wheel in a certain direction. It is important to understand the logic of where forces must be applied before programming the drivetrain(</span><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The video linked in the engineering of the wheels section is very helpful</span><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">). There are four main types of movement as demonstrated in the below image(I will be referring to this GoBilda diagram throughout the tutorial): forwards/backwards, strafing in a straight line, strafing at an angle, and rotating(left and right turning).&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:566px;height:593px;"><img src="https://lh3.googleusercontent.com/yVNMk_N6f3-FybasIagaV5WcMOBj2A--YVLvfJBs-xwSgprcqnSacH1zf--fYOwFnMsuDkdqK0GjC2y3op2oBv7Pzom_SF97k0z-WcTHLSA7-qIwuiHG1zobvHVT-FBUalluHRLEFIATINFudO9LOy0Pzdxd2_dH_FQCQFd3T4cwO0ADfDs-m6DwSkN4iQ" width="566" height="593" style="margin-left:0px;margin-top:0px;" /></span></span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Vertical Movement</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">When we move all the wheels forward the forces shown in the below image act on the robot ultimately moving the whole robot forwards. The forces created are diagonal to the wheels as the rollers are at a 45-degree angle to the wheel. Each force has an X component and a Y component (depicted by the dashed lines). When we put an equal force on each wheel, in the positive direction, we can see that the X components are canceled, allowing the Y components to move the robot forward.</span></p><br /><br /><br /><span style="border:none;transform:rotate(4.71rad);display:inline-block;overflow:hidden;width:578px;height:434px;"><img src="https://lh6.googleusercontent.com/QUrCpPgPI5WVQ-hQ-lGqLqxuYoQ-euypVGknwTJ6uePSM8CBs3HH0U-tYbZA-M9nBk1UOoS25OPObCpPsQJqLGE3eQfC9RUQOjaOpsWD4G0wjPlG7MdwuSSML4ldwXBuJDGmuFgRyFIwlJ-NJl6oSeJcxiHCWMmmDwdaB520owDtFNBVeuqyOOxIopObRQ" width="578" height="434" style="margin-left:0px;margin-top:0px;" /></span><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="width:100px;display:inline-block;position:relative;"></span></span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Strafe</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">To attain the motion of strafing we must move two diagonal wheels in one direction and the other two in the opposite direction. The forces for strafing are the same as vertical motion except the final force created is in the direction of the X component arrows. In this case, the Y components are canceled allowing the X component of the forces to move the robot horizontally. The below image depicts this:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="width:100px;display:inline-block;position:relative;"></span></span><span style="border:none;transform:rotate(4.71rad);display:inline-block;overflow:hidden;width:624px;height:468px;"><img src="https://lh4.googleusercontent.com/N5Sm3zyeLQ6QyuHdV8NAd_gEaHJWwREGawiKcCbvlVahLWdb6fBnCG-xEbC5BiKmJx-EF-PHPihzG-LooqwxabMuQkHALiKBT0W4mqxN3r3JRncuQOa1XfXFk3OzqXmj692741XcXp48c8hXN0S8BPuLY9GXJXfdswOrI4M4j5UhogWb6hY9vfriPXaXaA" width="624" height="468" style="margin-left:0px;margin-top:0px;" /></span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">To strafe the robot diagonally, we must simply eliminate one of the two forces created from the horizontal strafe so that the Y component is not canceled. To do this we move 2 of the diagonal wheels but keep the other two stationary. When this happens both the X and Y component of the forces act on </span><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;transform:rotate(4.71rad);display:inline-block;overflow:hidden;width:624px;height:468px;"><img src="https://lh6.googleusercontent.com/tziaAqKzl1rMHU_LxzQirb5bx4aShHBxRCTesr8H3ppQfGSgl2t6VOeZMeLXbtYM2u85UZxZLoet2kRPkOBL_7gk6YaRXoAd1RULU8MCOv6tDF-4fHvmanSdw5bogqymFthCmoYnOD7gr__qaRX5e8LhnTnQpCKarEcic_DSQ2LNtxfNH-orBNnA_Jvezw" width="624" height="468" style="margin-left:0px;margin-top:0px;" /></span></span><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">the robot, moving the robot in a diagonal fashion. The image below illustrates this: </span><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="width:100px;display:inline-block;position:relative;"></span></span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:12pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Rotation</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">The last type of motion is rotation. To attain this motion we must move the left wheels in one direction and the right wheels in the opposite direction. All forces created are canceled out with each other, not allowing the robot to move out of its position. However, the forces do create torque(A force that causes an object to rotate about its center) allowing the robot to rotate.&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-left: 72pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:13pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="width:100px;display:inline-block;position:relative;"></span></span><span style="border:none;transform:rotate(4.71rad);display:inline-block;overflow:hidden;width:624px;height:468px;"><img src="https://lh5.googleusercontent.com/nw4yWdHl1V1_WFg1equMDZDyUKB99qdd1ull3sABbuD0G6lzEtE7_dYf-P8308MbNlS0hQY5LrjB9a4IwXBHkKqPvfHdqDOkJLI6xDshHX0l5dakrTd8HXIEL8mqs7xZyRRNlDXpIEh7Sd66hmPBXhYFYedOSbY5ou0q2C-YrgPJjMiLSz0QunvPt8z66w" width="624" height="468" style="margin-left:0px;margin-top:0px;" /></span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:13pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Programming a Robot-Centric Drivetrain&nbsp;</span></p><p dir="ltr" style="line-height:1.38;text-indent: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Now we will start programming the robot in a Robot-Centric way. First, we need to declare a DcMotor for every wheel. Then we need to name the motors for the hardware map. This is the name that will show up in the driver station configurations. After doing this we must also reverse the front right and back right motors. We do this because the left and right motors are placed as a mirror image of each other and would move in opposite directions due to this. So, we must reverse either the left or the right motors. With most motors, you would choose to reverse the right motors because when powered with a positive value the motors would move in a clockwise direction. The code is shown below:&nbsp;</span></p><div dir="ltr" style="margin-left:0pt;" align="left">

private DcMotor frontRightMotor;private DcMotor frontLeftMotor;private DcMotor backRightMotor;private DcMotor backLeftMotor;frontRightMotor = hardwareMap.get(DcMotor.class, "frontRightMotor");frontLeftMotor = hardwareMap.get(DcMotor.class, "frontLeftMotor");backRightMotor = hardwareMap.get(DcMotor.class, "backRightMotor");backLeftMotor = hardwareMap.get(DcMotor.class, "backLeftMotor");frontRightMotor.setDirection(DcMotorSimple.Direction.REVERSE);backRightMotor.setDirection(DcMotorSimple.Direction.REVERSE);
--


</div><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">To sum it up, the mecanum drive is a great option for a drivetrain in FTC. You can program the mecanum drivetrain in a robot-centric or field-centric manner. Both of the drivetrain styles have their advantages and disadvantages.&nbsp;</span></p><p dir="ltr" style="line-height:1.38;text-indent: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">If you struggled to understand any of the concepts presented in this document please visit any of the websites given in the additional resources list. Additional resources are listed below (specific to field centric) and on page 12 (specific to robot-centric or general mecanum concepts). Also, I recommend that you reach out to veteran team members if you would like a deeper understanding.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:13pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Additional Resources/Citations For Field Centric</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Programmer from FTC team 11329 </span><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:italic;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">I.C.E Robotics</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><a href="https://gm0.org/en/latest/docs/software/tutorials/mecanum-drive.html" style="text-decoration:none;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Mecanum Drive - Game Manual 0</span></a><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;</span></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><a href="https://ftc-docs.firstinspires.org/en/latest/programming_resources/imu/imu.html#introduction" style="text-decoration:none;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Universal IMU Interface — FIRST Tech Challenge Docs 0.1 documentation</span></a></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><a href="https://www.youtube.com/watch?v=XHlK1nbRDqU" style="text-decoration:none;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Field Centric Drive for FTC - Matthew Lee's 2022 FLYSET Presentation - YouTube</span></a></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><a href="https://www.youtube.com/watch?v=2K4Di5ZCG3w" style="text-decoration:none;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Mecanum Drive auto-correct programming for FIRST Tech Challenge - YouTube</span></a></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><a href="https://www.youtube.com/watch?v=OiVmmQ_SHlA" style="text-decoration:none;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Rotating a Vector: Proof - YouTube</span></a></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><a href="https://matthew-brett.github.io/teaching/rotation_2d.html" style="text-decoration:none;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Formula for rotating a vector in 2D — Tutorials on imaging, computing and mathematics</span></a></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><a href="https://www.youtube.com/watch?v=gnSW2QpkGXQ" style="text-decoration:none;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">How to Use Mecanum Wheels in 200 Seconds - YouTube</span></a></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><a href="https://www.youtube.com/watch?v=edtk9thfwbM" style="text-decoration:none;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Trigonometry Identities: sin(x +/- y) = sin(x)cos(y) +/- cos(x)sin(y) - YouTube</span></a></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><a href="https://www.youtube.com/watch?v=VuQczhk7HOs" style="text-decoration:none;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Trigonometry Identities: cos(x +/- y) = cos(x)cos(y) -/+ sin(x)sin(y) - YouTube</span></a></p><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><a href="https://www.youtube.com/watch?v=i3bjEOA5_zc&amp;t=585s" style="text-decoration:none;"><span style="font-size:11pt;font-family:Calibri,sans-serif;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Trigonometry - How To Solve Right Triangles - YouTube</span></a></p><br /><br /></b>

**###  Programming a Mecanum Drivetrain**

The mecanum drive is one of the most common drivetrains used in FTC. The main reason for this is that the mecanum drive opens up a wide variety of movement allowing for speed and efficiency. Mecanum wheels allow the robot to move forward, backward, left, and right, but also adds a movement called strafe, where the robot can 'slide' to the side. This movement to the side is called strafing. [Here](https://www.youtube.com/watch?v=pP8ajNMx84k) is an example of the strafing movement.
Before we get further into the tutorial it is important to know the programming language Java. [Here](https://www.youtube.com/watch?v=eIrMbAQSU34) is a short course on the language. If you decide not to use Java, FTC also allows block coding. This tutorial will use Java, but if you choose to use blocks I still recommend reading the tutorial to learn the concepts of programming a mecanum drivetrain. Also, in this tutorial, we will use the Android Studio software to code. This [article](https://www.firstinspires.org/sites/default/files/uploads/resource_library/ftc/android-studio-guide.pdf) will walk you through installation and how to use Android Studio. I highly recommend using Android Studios, but if you are unable to you can use a web-based version of it called [OnBotJava](https://www.firstinspires.org/sites/default/files/uploads/resource_library/ftc/onbot-java-guide.pdf). 

**Engineering and Placement of The Mecanum Wheels**
The mecanum drive allows the robot to move in any direction due to the engineering of the mecanum wheels. The mecanum wheels have their rollers at a 45-degree angle from the wheel. Because of this, when the mecanum wheels drive on the ground, the force created is 45 degrees from the wheel. With this feature, the robot can be moved in almost any direction. [Great video on the engineering of mecanum wheels and how their special movement is achieved.](https://www.youtube.com/watch?v=noqBUEgyQ8A) However, in order to get the best results, the wheels must also be positioned properly. The wheels should be placed on the robot such that the rollers of the wheels form an X when looking at the robot from above. The image to the right shows the “X” formed by the wheels. The image also shows that the force produced by the mecanum wheel is diagonal because its rollers are angled at 45 degrees. Splitting up the diagonal force we can see the Y component (vertical orange arrows) and the X component (horizontal blue arrow). We will be exploring these components in detail later on.

Robot-Centric VS Field-Centric 
The two ways of programming a drivetrain are robot-centric and field-centric. In a robot-centric drivetrain, the robot moves relative to itself. For example, if the driver were to push forward on the controller the robot would go in the direction where its front face is pointing. On the other hand, a field-centric drivetrain will move the robot relative to the field. In this case, if the driver were to push forward on the controller the robot would go in the direction of the field’s front face. The robot-centric drivetrain is easier to code and great for beginners. However, the driver must know at all times where the front face of the robot is. Both the robot-centric and the field-centric drive train have their advantages and the choice between the two is highly based on driver preference.  

The Logic of Forces in Mecanum Drive 
To move the robot in the desired direction we must move each mecanum wheel in a certain direction. It is important to understand the logic of where forces must be applied before programming the drivetrain(The video linked in the engineering of the wheels section is very helpful). There are four main types of movement as demonstrated in the below image(I will be referring to this GoBilda diagram throughout the tutorial): forwards/backwards, strafing in a straight line, strafing at an angle, and rotating(left and right turning). 


Vertical Movement
When we move all the wheels forward the forces shown in the below image act on the robot ultimately moving the whole robot forwards. The forces created are diagonal to the wheels as the rollers are at a 45-degree angle to the wheel. Each force has an X component and a Y component (depicted by the dashed lines). When we put an equal force on each wheel, in the positive direction, we can see that the X components are canceled, allowing the Y components to move the robot forward.





**Strafe**
To attain the motion of strafing we must move two diagonal wheels in one direction and the other two in the opposite direction. The forces for strafing are the same as vertical motion except the final force created is in the direction of the X component arrows. In this case, the Y components are canceled allowing the X component of the forces to move the robot horizontally. The below image depicts this:            
 


To strafe the robot diagonally, we must simply eliminate one of the two forces created from the horizontal strafe so that the Y component is not canceled. To do this we move 2 of the diagonal wheels but keep the other two stationary. When this happens both the X and Y component of the forces act on the robot, moving the robot in a diagonal fashion. The image below illustrates this: 
Rotation
The last type of motion is rotation. To attain this motion we must move the left wheels in one direction and the right wheels in the opposite direction. All forces created are canceled out with each other, not allowing the robot to move out of its position. However, the forces do create torque(A force that causes an object to rotate about its center) allowing the robot to rotate. 


Programming a Robot-Centric Drivetrain 
Now we will start programming the robot in a Robot-Centric way. First, we need to declare a DcMotor for every wheel. Then we need to name the motors for the hardware map. This is the name that will show up in the driver station configurations. After doing this we must also reverse the front right and back right motors. We do this because the left and right motors are placed as a mirror image of each other and would move in opposite directions due to this. So, we must reverse either the left or the right motors. With most motors, you would choose to reverse the right motors because when powered with a positive value the motors would move in a clockwise direction. The code is shown below: 
private DcMotor frontRightMotor;
private DcMotor frontLeftMotor;
private DcMotor backRightMotor;
private DcMotor backLeftMotor;

frontRightMotor = hardwareMap.get(DcMotor.class, "frontRightMotor");
frontLeftMotor = hardwareMap.get(DcMotor.class, "frontLeftMotor");
backRightMotor = hardwareMap.get(DcMotor.class, "backRightMotor");
backLeftMotor = hardwareMap.get(DcMotor.class, "backLeftMotor");

frontRightMotor.setDirection(DcMotorSimple.Direction.REVERSE);
backRightMotor.setDirection(DcMotorSimple.Direction.REVERSE);


Now, we must set power to each wheel in a way that the wheels of the robot move in the way shown in the GoBilda diagram. In order for the wheels to be powered correctly we must find the equations of power for each wheel. 
The first thing we should do is create a double variable for vertical movement(forward, backward), horizontal movement(strafe), and rotation(turning). We will use these variables to set the power of each wheel. We will set the value of all these variables to a certain button on the controller of the robot. However, the value of the vertical variable will be negative to make the motors rotate in a clockwise direction.  The variables with their values are shown below. 

double verticalMovement = -gamepad1.left_stick_y;
double strafe = gamepad1.left_stick_x;
double turning = gamepad1.right_stick_x;


Now we will use the method setPower() on each wheel to set the power of each wheel with the variables we made above. The first thing we know is that to go forwards or backwards we must move every single wheel forwards or backwards. So, what we can start with is setting the power of each wheel to the vertical movement variable. When we go completely forward with the controller, all the wheels will be set to a power of 1 and when we go backward the wheels will be set to a power of -1. The code is shown below. 

frontRightMotor.setPower(verticalMovement);
backRightMotor.setPower(verticalMovement);
frontLeftMotor.setPower(verticalMovement);
backLeftMotor.setPower(verticalMovement);


Now we will add the horizontal variable to the power of the wheel in order to strafe. As you can see in the Go Bilda diagram, two diagonal wheels move in one direction while the other two  move in the opposite direction. So, we must add the strafe variable to two of the diagonals and subtract the strafe variable from the other two diagonal wheels. If we go right on the controller the vertical value is set to 0, setting the power of the wheels to the X value. However, if we want to create a diagonal strafe we must push the joystick in a diagonal direction. Let us take the example of moving to the front and right. Two of the diagonal wheels will be set to the power of 1 + 1 =  2 (1 is from the vertical variable and the other 1 is from the strafe variable). The 2 will be changed to a 1 by the Software Development Kit(SDK) as the power cannot be set to a value greater than 1. On the other hand, the other diagonal wheels will be set to a power of 1 - 1 = 0. Two diagonal wheels will move forward since they have a power of 1 and the other two will not move since they have a power of 0 allowing an angled strafe. The code is shown below.    

frontRightMotor.setPower(verticalMovement - strafe);
backRightMotor.setPower(verticalMovement + strafe);
frontLeftMotor.setPower(verticalMovement + strafe);
backLeftMotor.setPower(verticalMovement - strafe);


The last thing we will add to the set power method is the rotation variable. As you can see in the Go Bilda diagram, you must move the right wheels in one direction and the left wheels in the opposite direction. So, you must add or subtract the rotation variable from the right wheels and do the opposite with the left wheels. After that, the math behind strafing and rotation is the same. To create a rightward curve the same principle applies as when creating a rightward diagonal strafe.  

frontRightMotor.setPower(verticalMovement - strafe - turning);
backRightMotor.setPower(verticalMovement + strafe - turning);
frontLeftMotor.setPower(verticalMovement + strafe + turning);
backLeftMotor.setPower(verticalMovement - strafe + turning);


Now that we have the main parts of our drive train coded we can add some things to improve our program. The first thing we can do is multiply the strafe variable by a number slightly higher than 1 in order to stop flawed strafing.  We will multiply the variable by 1.1 but you can change the value as needed. We need to do this because the mecanum drive is less efficient at transferring power into speed while strafing because some of the energy goes into spinning the rollers (This also means that strafing is slower than other movements on a mecanum drive). When we multiply the power by a number slightly greater than 1, it ensures that the strafe speed will be the same as the other speeds. This is important as it improves accuracy for angled driving.  

double strafe = gamepad1.left_stick_x * 1.1;


The second thing that we can do to improve our program is to make sure that the power of the wheels does not go above 1. If the power does go above 1, the SDK will truncate the power and read the power as 1. The program will not have an error, but this will not apply the correct power to each wheel of the robot. Due to this incorrect ratio between the powers, the movement will not be consistent. What we can do to solve this problem is divide the power of every wheel by a certain number so that every power is less than 1 and the ratio of the power of each wheel stays the same. To find what number we must divide the power of each wheel by, we must figure out if the absolute value(Math.abs method) of each of the power variables(vertical movement, strafe, turning) added together is greater than or less than 1(use the Math.max method for this). If it is greater than 1, we use that value to divide and if not, we divide the power of each wheel by 1 (We use the variable maintainRatio to divide. It will hold either the value of the variables added up or 1). We use the absolute value of each variable because if they are negative, we do not want to divide by a negative number and have an issue in direction while driving.  

double maintainRatio = Math.max(Math.abs(verticalMovement) + Math.abs(strafe) + Math.abs(turning),1);
frontRightMotor.setPower((verticalMovement - strafe - turning)/maintainRatio);
backRightMotor.setPower((verticalMovement + strafe - turning)/maintainRatio);
frontLeftMotor.setPower((verticalMovement + strafe + turning)/maintainRatio);
backLeftMotor.setPower((verticalMovement - strafe + turning)/maintainRatio);


One thing we can do to make driving easier is add brakes. To do this we will essentially say that we the power on the gamepad is equal to zero set the power of the motor to zero. This will eliminate the robot from drifting as the motor’s power will instantly be set to zero when the power in the gamepad is set to 0. The code for this is shown below.  
frontRightMotor.setZeroPowerBehavior(DcMotor.ZeroPowerBehavior.BRAKE);
frontLeftMotor.setZeroPowerBehavior(DcMotor.ZeroPowerBehavior.BRAKE);
backRightMotor.setZeroPowerBehavior(DcMotor.ZeroPowerBehavior.BRAKE);
backLeftMotor.setZeroPowerBehavior(DcMotor.ZeroPowerBehavior.BRAKE);


To see the powers in real-time, we can print out the power of each wheel on the driver station. To do this we must use telemetry. There are two simple methods we must use. One is telemetry.addData, through which we can add values to print. The first parameter in this method is a caption and the other parameter is where we place the value. Once we have added all the values we wish to print, we can call the telemetry.update() method which prints all the information onto the driver station. 
   
telemetry.addData("frontRightMotor power: ", frontRightMotor.getPower());
telemetry.addData("frontLeftMotor power: ", frontLeftMotor.getPower());
telemetry.addData("backRightMotor power: ", backRightMotor.getPower());
telemetry.addData("backLeftMotor power: ", backLeftMotor.getPower());
telemetry.update();


Now to run the code we must organize it in a special way. One thing that is necessary for the code to run is to import libraries. We will import DcMotor, DcMotorSimple, Gamepad, and HarwareMap. You can write out the import, but an easier way is to type the class name (DcMotor, Gamepad, etc), which will automatically import the library. 
	Now inside the class, we will create the motors. After that, we will create the gamepad and telemetry so that we can take gamepad values and print them out with telemetry. We will create a special type of method called a constructor, this is a special type of method that will run automatically when an object of the class is made. To learn more about constructors and object oriented programming please click [here](https://www.youtube.com/watch?v=ew5rjzzp2nM). The name of the constructor is the same as the name of the class and a constructor does not have a return type. Inside the constructor we will include our hardware mapping (for driver station), reverse the right motors, and add brakes. We will also initialize gamepad and telemetry.  Inside the loop() method, we will include the code to set the power of each wheel.     

package org.firstinspires.ftc.teamcode.Omkar;

import com.qualcomm.robotcore.hardware.DcMotor;
import com.qualcomm.robotcore.hardware.DcMotorSimple;
import com.qualcomm.robotcore.hardware.Gamepad;
import com.qualcomm.robotcore.hardware.HardwareMap;

import org.firstinspires.ftc.robotcore.external.Telemetry;

public class RobotCentricDriveTrain {

   private DcMotor frontRightMotor;
   private DcMotor frontLeftMotor;
   private DcMotor backRightMotor;
   private DcMotor backLeftMotor;


   Gamepad gamepad;
   Telemetry telemetry;
   public RobotCentricDriveTrain(HardwareMap hardwareMap, Gamepad gamepad, Telemetry telemetry) {
       this.gamepad = gamepad;
       this.telemetry = telemetry;
       frontRightMotor = hardwareMap.get(DcMotor.class, "frontRightMotor");
       frontLeftMotor = hardwareMap.get(DcMotor.class, "frontLeftMotor");
       backRightMotor = hardwareMap.get(DcMotor.class, "backRightMotor");
       backLeftMotor = hardwareMap.get(DcMotor.class, "backLeftMotor");

       frontRightMotor.setDirection(DcMotorSimple.Direction.REVERSE);
       backRightMotor.setDirection(DcMotorSimple.Direction.REVERSE);
   }

   public void loop() {
       double verticalMovement = -gamepad.left_stick_y;
       double strafe = gamepad.left_stick_x * 1.1;
       double turning = gamepad.right_stick_x;
       double maintainRatio = Math.max(Math.abs(verticalMovement) + Math.abs(strafe) + Math.abs(turning), 1);
       frontRightMotor.setPower((verticalMovement - strafe - turning) / maintainRatio);
       backRightMotor.setPower((verticalMovement + strafe - turning) / maintainRatio);
       frontLeftMotor.setPower((verticalMovement + strafe + turning) / maintainRatio);
       backLeftMotor.setPower((verticalMovement - strafe + turning) / maintainRatio);
       telemetry.addData("frontRightMotor power: ", frontRightMotor.getPower());
       telemetry.addData("frontLeftMotor power: ", frontLeftMotor.getPower());
       telemetry.addData("backRightMotor power: ", backRightMotor.getPower());
       telemetry.addData("backLeftMotor power: ", backLeftMotor.getPower());
       telemetry.update();

   }
}



Now to run the drivetrain we will create a separate class. We will include @Teleop to display this code in the Teleop section on the driver station. Now we will create a class called drivetrain for our code and this class will extend LinearOpMode. OpMode and LinearOpMode are two basic classes that FTC provides ([Learn more here](https://gm0.org/en/latest/docs/software/getting-started/linear-opmode-vs-opmode.html)). In this tutorial, we will be using the class LinearOpMode. When we use the keyword extends, we are basically saying that all the things in the LinearOpMode class will come into our class([Learn more here](https://www.digitalocean.com/community/tutorials/inheritance-java-example)). We must also create an object of the DriveTrain class(check out this [link](https://www.w3schools.com/java/java_oop.asp) for more information on object-oriented programming). We will then create the main method in the LinearOpMode class, runOpMode, that runs automatically when the class is initialized in the driver station. Inside this method we will initialize the object(the constructor in the RobotCentricDriveTrain class will run here). After that once the start button is pressed on the driver station we will run a loop in which we call the loop method from the other class. This loop will keep running until the stop button is pressed. 

package org.firstinspires.ftc.teamcode.Omkar;


import com.qualcomm.robotcore.eventloop.opmode.LinearOpMode;
import com.qualcomm.robotcore.eventloop.opmode.TeleOp;

@TeleOp
public class RobotCentricRun extends LinearOpMode {

   RobotCentricDriveTrain drive;

   @Override
   public void runOpMode() {
       drive = new RobotCentricDriveTrain(hardwareMap,gamepad1, telemetry); 
       waitForStart();
       while(opModeIsActive()) {
           drive.loop();
       }

   }

}


  This was an in depth explanation on programming a robot centric mecanum drivetrain. If you would like a simpler tutorial please check out this [link](https://docs.google.com/document/d/1nqf11p4HfafXM38SquxA826XlBVPjckPQKKQsfhWfIA/edit?usp=sharing). If you were unable to understand any of the concepts in this tutorial, I have listed all the resources I used to create this document below. You can check them out and explore more on your own. I recommend contacting veteran FTC team members if you still have difficulty understanding (I needed to get some help from other teams to understand some of the logic). 

Additional Resources/Citations 
Programmer from FTC team 11329 I.C.E Robotics
[Mecanum Drive - Game Manual 0](https://gm0.org/en/latest/docs/software/tutorials/mecanum-drive.html) 
[The Brilliant Engineering of Mecanum Wheels! - YouTube](https://www.youtube.com/watch?v=noqBUEgyQ8A)
[How to Use Mecanum Wheels in 200 Seconds - YouTube](https://www.youtube.com/watch?v=gnSW2QpkGXQ)
[How To Program a Mecanum Drive Train (teleOp) - YouTube](https://www.youtube.com/watch?v=TSCD2fjNh0I)
[Mecanum Wheels Tips & Tricks - YouTube](https://www.youtube.com/watch?v=YJaX3vQ6kHw)
[FTC Mecanum Drive Train: Pros, Cons, Programming Tutorial - YouTube](https://www.youtube.com/watch?v=PbCxBGDR_Bw)
[Mecanum Wheels Tutorial - YouTube](https://www.youtube.com/watch?v=0QR8jU3x3FE)
[FTC 2 Minute Tutorial: Mecanum Drivetrain - YouTube](https://www.youtube.com/watch?v=SdcV15RQxkQ)
[Mecanum wheel - Wikipedia](https://en.wikipedia.org/wiki/Mecanum_wheel)
[Drivebases - FTCLib Docs](https://docs.ftclib.org/ftclib/features/drivebases)
[Using Telemetry - Game Manual 0](https://gm0.org/en/latest/docs/software/tutorials/using-telemetry.html)
[Android-studio-guide.pdf](https://www.firstinspires.org/sites/default/files/uploads/resource_library/ftc/android-studio-guide.pdf)
[Java With Mosh](https://www.youtube.com/watch?v=eIrMbAQSU34)
Programming a Field-Centric Drivetrain

Now we will start programming a field-centric mecanum drivetrain. The field-centric drivetrain code has many similarities with the robot-centric drive train as we will still need to create 4 motors, name them for the hardware map, reverse the right motors, create 3 variables(verticalMovement, strafe, turning) to set the power of the robot, set the power of the robot with the same equation, and maintain the ratio of the powers in case they go above 1. The main different thing we must do in a field-centric drive is rotate the translation joystick (strafe and verticalMovement) opposite to the angle of the robot. So, if the robot has been rotated -90 degrees (which is 90 degrees clockwise) we must rotate the joystick 90 degrees (which is 90 degrees counterclockwise). However, it is important to note that we are not rotating the joystick but the inputs of it. These inputs are vectors.       

To get the robot's angle we must use a tool called IMU (Inertial Measurement unit). IMU is a device that provides the orientation of an object. An IMU is included inside all control hubs in FTC. To get the robot’s orientation the robot coordinate system is used. The robot coordinate system has 3 axes: The X-axis which points out the right side of the robot, the Y-axis which points out the front of the robot, and the Z-axis which points up to the sky. The Heading or Yaw is the measure of the rotation about the Z-axis, the Pitch is the rotation about the X-axis, and the Roll is the rotation about the Y-axis. For the field centric drive we will be using the heading/yaw.   

Now we will configure the IMU. There are two different classes for imu and both of them are configured in a different way. In this tutorial we will be using the BN0055IMU class. However, you can find instructions on configuring the IMU class on this [document](https://docs.google.com/document/d/1WoZ8u_xMO5065EWTU47jnGaRTJMC62EuOYveYqTTpXI/edit?usp=sharing). Like all configurations, we will use hardwareMap.get(). However, the imu needs to be initialized in a special way.  We will also set the measure of the heading to Radians as this will help us in our future calculations. 

imu = hardwareMap.get(BNO055IMU.class, "imu");
BNO055IMU.Parameters parameters = new BNO055IMU.Parameters();
parameters.angleUnit = BNO055IMU.AngleUnit.RADIANS;
imu.initialize(parameters);


Now we will create a variable to store the heading of the robot. To do this we will get the first angle using the IMU. The first angle is the angle of rotation about the Z-axis which is the heading.
 
double heading = imu.getAngularOrientation().firstAngle;


We will then choose a button to reset the heading of the robot. The IMU automatically resets when the OpMode changes (Autonomous to Teleop). However, it is useful to have a button to reset the heading in case there is a disconnect or any other failure. To reset the heading we simply have to make a conditional statement saying that if a button is pressed, reset the heading. In this tutorial, we will be using the right bumper to reset the heading. 
if (gamepad1.right_bumper) {
   imu.resetYaw();
}

Now we will rotate the joystick counter to the robot’s heading. To do this we must treat the joystick inputs as vectors and then rotate them according to the position of the robot. To review from before, the vectors for translating in a robot-centric drive train are shown below.  
Take a close look at the forward vectors. Now let us assume that we want to go forward in our field-centric drive train but the robot is rotated -90 degrees (90 degrees in a clockwise direction). So, to go forward the forces that act on the robot are the same as strafing to the left. So, we must add code so that when we go forward on the joystick the robot strafes to the left. To do this we must rotate the vectors using the 2D vector rotation formula given below. To view a proof of the formula click [here](https://matthew-brett.github.io/teaching/rotation_2d.html). 
x2=x1cos()-y1sin()   
y2=x1cos()+y1sin()   
Before we get too much into the formula, notice the similarity between the left strafe and forward vector diagrams. To understand this similarity better let us try to make the left strafe diagram using the forward diagram. The first image shown below is the normal forward diagram. In the second image we rotate the whole robot -90 degrees (90 degrees clockwise) meaning that the heading of the robot is -90 degrees. After that we rotate the position of the vectors counter to the heading of the robot at a 90 degree angle(This is what we mean my rotating the joystick counter to the heading of the robot). 













Now that we know what vectors we must rotate and we must rotate them with the vector rotation formula let us take a look at why the formula works. Let us start with a vector on a coordinate plane. The vector is named A and has coordinates <x,y>. 

Now we will create a right triangle out of this vector. The vector will become the hypotenuse of the triangle and the x and y coordinates will become the lengths of legs of the triangle. We will use the angle a to calculate the lengths of x and y. In trigonometry the sine function is equal to the opposite side of the angle(y)/hypotenuse(the vector). So, sin(a) = y/h and y = h(sin(a)). To find the value of x we will use cosine which is equal to the adjacent side of the angle(x)/hypotenuse(the vector). So, cos(a) = x/h and x=h(cos(a)). For a full tutorial on right triangle trigonometry please click [here](https://www.youtube.com/watch?v=i3bjEOA5_zc&t=585s). 
 
Now we will rotate vector A by angle b, becoming A2. It is important to note that the length of the vector h will stay the same despite this rotation. Now we will once again make a right triangle out of this vector. The length of the vector(or h) will be the hypotenuse while x2 and y2 are the length of the legs of the triangle. To find the length of y2 and x2 we will again need an angle. We will be using the angle formed by the hypotenuse and leg x2 and its value is a+b. Using the sine and cosine functions we can find that the length of y2 is h(sin(a+b)) and the length of x2 is h(cos(a+b)).   

Through this process we have derived these two equations: y2=h(sin(a+b)) and x2=h(cos(a+b)). When we take the sine or cosine of two numbers which are being added together there are some special rules. The first rule says that h*sin(a+b) =h* sin(a)cos(b) + h*cos(a)sin(b). To view a proof on this rule click [here](https://www.youtube.com/watch?v=edtk9thfwbM). The second rule says that h*cos(a+b) = h*cos(a)cos(b) - h*sin(a)sin(b). To view a proof on this rule click [here](https://www.youtube.com/watch?v=VuQczhk7HOs). Now we will simplify these two equations. Recalling from the diagram above we know that x=h(cos(a)) and y=h(sin(a)). After replacing x and y in both equations we get: x2=x*cos(b)-y*sin(b) and y2=x*sin(b)+y*cos(b). This is the vector rotation formula. If we simply change the angle variable “b” into theta and change the x and y into x1 and y2 we will get the vector rotation formula shown below. For more information on the vector rotation formula click [here](https://www.youtube.com/watch?v=OiVmmQ_SHlA).      
x2=x1cos()-y1sin()   
y2=x1cos()+y1sin() 
Now let us take a look at the code we must write to rotate the vectors. The program we write for this is essentially the 2D rotation formula, but we must replace the variables in the formula with variables that we create in the code. We will replace y1 with the variable verticalMovement and x1 with the variable strafe. We will replace theta with the robot’s heading. However, since we wish to rotate the joystick counter to the heading of the robot we must replace theta with negative heading. To replace x2 and y2, we will create two new variables called rotatedStrafe and rotatedVerticalMovement respectively. We will be plugging in these variables into the setPower equations instead of strafe and verticalMovement later on. 
 double rotatedStrafe = (strafe * Math.cos(-heading)) - (verticalMovement * Math.sin(-heading));
double rotatedVerticalMovement = (strafe * Math.sin(-heading)) + (verticalMovement * Math.cos(-heading));

Now that we have the translation joystick adjusted for a field centric drive we will set the power of the motors. We will follow the same format as the robot centric drive except we will replace verticalMovement and strafe as stated above. 
double maintainRatio = Math.max(Math.abs(rotatedVerticalMovement) + Math.abs(rotatedStrafe) + Math.abs(turning), 1);
frontRightMotor.setPower((rotatedVerticalMovement - rotatedStrafe - turning) / maintainRatio);
backRightMotor.setPower((rotatedVerticalMovement + rotatedStrafe - turning) / maintainRatio);
frontLeftMotor.setPower((rotatedVerticalMovement + rotatedStrafe + turning) / maintainRatio);
backLeftMotor.setPower((rotatedVerticalMovement - rotatedStrafe + turning) / maintainRatio);


To understand vector rotation in the code better let us look at an example. Assume that we have the robot’s front face in the direction of the field's front face, but then we rotate the robot -90 degrees(90 degrees clockwise) so that its left front is facing the front. Now let us assume that we want to go forward(strafe left according to robot centric). Since we are going forward we know that the verticalMovement variable will have a value of positive 1 and the strafe variable will have a value of 0. Since the robot is rotated at a -90 degree angle we will plug in -90 for the heading. When we plug in all the values in the equation we can see that the resulting movement is a strafe to the left. 
	
 double rotatedStrafe = (0 * Math.cos(-(-90))) - (1 * Math.sin(-(-90)));
double rotatedVerticalMovement = (0 * Math.sin(-(-90))) + (1 * Math.cos(-(-90)));


When we solve the equation we find that the value of rotatedStrafe is -1 and the value of rotatedVerticalMovement is 0. When we plug these values into the equations to set the power of the motors we find that the frontRightMotor and backLeftMotor will move in a forward direction while the other two wheels will move backwards. If you recall from the GoBilda diagram, this is the exact wheel movement we need for a strafe to the left. 

We will follow the same structure in the final code for a field-centric drive train as in robot centric. The final code is shown below. The only difference is that we must import the BN0055IMU class. Also, to run the drivetrain I recommend that you make an object of this class in a Teleop run class like we did for robot centric. To view an example of this you can take a look at how we ran the robot-centric drive train code. 

package org.firstinspires.ftc.teamcode.Omkar;

import com.qualcomm.hardware.bosch.BNO055IMU;
import com.qualcomm.robotcore.hardware.DcMotor;
import com.qualcomm.robotcore.hardware.DcMotorSimple;
import com.qualcomm.robotcore.hardware.Gamepad;
import com.qualcomm.robotcore.hardware.HardwareMap;
import org.firstinspires.ftc.robotcore.external.Telemetry;


public class FieldCentricDriveTrain {
   private DcMotor frontRightMotor;
   private DcMotor frontLeftMotor;
   private DcMotor backRightMotor;
   private DcMotor backLeftMotor;
   private BNO055IMU imu;

   Gamepad gamepad;
   Telemetry telemetry;
   public FieldCentricDriveTrain(HardwareMap hardwareMap, Gamepad gamepad, Telemetry telemetry) {
       this.gamepad = gamepad;
       this.telemetry = telemetry;
       frontRightMotor = hardwareMap.get(DcMotor.class, "frontRightMotor");
       frontLeftMotor = hardwareMap.get(DcMotor.class, "frontLeftMotor");
       backRightMotor = hardwareMap.get(DcMotor.class, "backRightMotor");
       backLeftMotor = hardwareMap.get(DcMotor.class, "backLeftMotor");

       frontRightMotor.setDirection(DcMotorSimple.Direction.REVERSE);
       backRightMotor.setDirection(DcMotorSimple.Direction.REVERSE);

       imu = hardwareMap.get(BNO055IMU.class, "imu");
       BNO055IMU.Parameters parameters = new BNO055IMU.Parameters();
       parameters.angleUnit = BNO055IMU.AngleUnit.RADIANS;
       imu.initialize(parameters);

   }
   public void loop() {
       double verticalMovement = -gamepad.left_stick_y;
       double strafe = gamepad.left_stick_x * 1.1;
       double turning = gamepad.right_stick_x;
       double heading = imu.getAngularOrientation().firstAngle;

       double rotatedStrafe = (strafe * Math.cos(-heading)) - (verticalMovement * Math.sin(-heading));
       double rotatedVerticalMovement = (strafe * Math.sin(-heading)) + (verticalMovement * Math.cos(-heading));

       double maintainRatio = Math.max(Math.abs(rotatedVerticalMovement) + Math.abs(rotatedStrafe) + Math.abs(turning), 1);
       frontRightMotor.setPower((rotatedVerticalMovement - rotatedStrafe - turning) / maintainRatio);
       backRightMotor.setPower((rotatedVerticalMovement + rotatedStrafe - turning) / maintainRatio);
       frontLeftMotor.setPower((rotatedVerticalMovement + rotatedStrafe + turning) / maintainRatio);
       backLeftMotor.setPower((rotatedVerticalMovement - rotatedStrafe + turning) / maintainRatio);
       telemetry.addData("frontRightMotor power: ", frontRightMotor.getPower());
       telemetry.addData("frontLeftMotor power: ", frontLeftMotor.getPower());
       telemetry.addData("backRightMotor power: ", backRightMotor.getPower());
       telemetry.addData("backLeftMotor power: ", backLeftMotor.getPower());
       telemetry.update();
   }

}


Below is an example of how you can run the drive train. 

package org.firstinspires.ftc.teamcode.Omkar;


import com.qualcomm.robotcore.eventloop.opmode.LinearOpMode;
import com.qualcomm.robotcore.eventloop.opmode.TeleOp;


@TeleOp
public class FieldCentricRun extends LinearOpMode {

   FieldCentricDriveTrain drive; 

   @Override
   public void runOpMode() {
       drive = new FieldCentricDriveTrain(hardwareMap, gamepad1, telemetry);
       waitForStart();
       while(opModeIsActive()) {
           drive.loop();
       }

   }

}




To sum it up, the mecanum drive is a great option for a drivetrain in FTC. You can program the mecanum drivetrain in a robot-centric or field-centric manner. Both of the drivetrain styles have their advantages and disadvantages. 
If you struggled to understand any of the concepts presented in this document please visit any of the websites given in the additional resources list. Additional resources are listed below (specific to field centric) and on page 12 (specific to robot-centric or general mecanum concepts). Also, I recommend that you reach out to veteran team members if you would like a deeper understanding.     

Additional Resources/Citations For Field Centric
Programmer from FTC team 11329 I.C.E Robotics
[Mecanum Drive - Game Manual 0](https://gm0.org/en/latest/docs/software/tutorials/mecanum-drive.html) 
[Universal IMU Interface — FIRST Tech Challenge Docs 0.1 documentation](https://ftc-docs.firstinspires.org/en/latest/programming_resources/imu/imu.html#introduction)
[Field Centric Drive for FTC - Matthew Lee's 2022 FLYSET Presentation - YouTube](https://www.youtube.com/watch?v=XHlK1nbRDqU)
[Mecanum Drive auto-correct programming for FIRST Tech Challenge - YouTube](https://www.youtube.com/watch?v=2K4Di5ZCG3w)
[Rotating a Vector: Proof - YouTube](https://www.youtube.com/watch?v=OiVmmQ_SHlA)
[Formula for rotating a vector in 2D — Tutorials on imaging, computing and mathematics](https://matthew-brett.github.io/teaching/rotation_2d.html)
[How to Use Mecanum Wheels in 200 Seconds - YouTube](https://www.youtube.com/watch?v=gnSW2QpkGXQ)
[Trigonometry Identities: sin(x +/- y) = sin(x)cos(y) +/- cos(x)sin(y) - YouTube](https://www.youtube.com/watch?v=edtk9thfwbM)
[Trigonometry Identities: cos(x +/- y) = cos(x)cos(y) -/+ sin(x)sin(y) - YouTube](https://www.youtube.com/watch?v=VuQczhk7HOs)
[Trigonometry - How To Solve Right Triangles - YouTube](https://www.youtube.com/watch?v=i3bjEOA5_zc&t=585s)