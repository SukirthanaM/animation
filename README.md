# Ex.No: 11 Develop a application to add animations to ImageView,Move,blink,fade,clockwise,zoom,slide operations are perform in android studio.


## AIM:

To develop a application to add animation to imageview,move,blink,fade,clockwise,zoom,slide operation using Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Latest Version)

## ALGORITHM:

1. Open Android Studio and create a new Android project.
2. Design the user interface using a LinearLayout with an ImageView and seven Buttons.
3. Add six buttons for Blink, Clockwise, Fade, Move, Slide and Zoom animations, and one Stop Animation button.
4. Create an `anim` resource folder inside the `res` folder.
5. Create six animation XML files: `blink.xml`, `rotate.xml`, `fade.xml`, `move.xml`, `slide.xml` and `zoom.xml`.
6. Write the animation code in each XML file to perform the respective animation effects.
7. In `MainActivity.java`, connect the ImageView and buttons using `findViewById()`.
8. Use `AnimationUtils.loadAnimation()` to load the selected animation and `startAnimation()` to apply it to the ImageView.
9. Use `clearAnimation()` to stop the animation when the Stop Animation button is clicked.
10. Run the application and test all six animation operations.


## PROGRAM:
```
/*
Program to display animation operation”.
Developed by: Sukirthana M
Registeration Number : 212224220112
*/
```
## Java Code:
```
package com.example.exp_6;


import android.os.Bundle;
import android.view.View;
import android.view.animation.Animation;
import android.view.animation.AnimationUtils;
import android.widget.Button;
import android.widget.ImageView;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    ImageView imageView;
    Button blink, rotate, fade, move, slide, zoom, stop;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        imageView = findViewById(R.id.imageView);

        blink = findViewById(R.id.Blink);
        rotate = findViewById(R.id.ClockWise);
        fade = findViewById(R.id.Fade);
        move = findViewById(R.id.Move);
        slide = findViewById(R.id.Slide);
        zoom = findViewById(R.id.Zoom);
        stop = findViewById(R.id.StopAnimation);

        createAnimation(blink, R.anim.blink);
        createAnimation(rotate, R.anim.rotate);
        createAnimation(fade, R.anim.fade);
        createAnimation(move, R.anim.move);
        createAnimation(slide, R.anim.slide);
        createAnimation(zoom, R.anim.zoom);

        stop.setOnClickListener(v -> imageView.clearAnimation());
    }

    private void createAnimation(View view, int animResId) {
        view.setOnClickListener(v -> {
            Animation animation =
                    AnimationUtils.loadAnimation(MainActivity.this, animResId);

            imageView.startAnimation(animation);
        });
    }
}
```
## XML Code:
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:layout_marginTop="0dp"
    android:background="#000000"
    android:backgroundTint="#000000"
    android:orientation="vertical"
    tools:context=".MainActivity">

    <ImageView
        android:id="@+id/imageView"
        android:layout_width="200dp"
        android:layout_height="200dp"
        android:layout_gravity="center_horizontal"
        android:layout_marginTop="40dp"
        app:srcCompat="@drawable/android" />

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal">

        <Button
            android:id="@+id/Blink"
            android:layout_width="wrap_content"
            android:layout_height="50dp"
            android:layout_marginTop="25dp"
            android:layout_weight="1"
            android:backgroundTint="#8BC34A"
            android:text="Blink"
            android:textColorLink="#FFFFFF"
            android:textSize="14sp"
            android:textStyle="bold" />

        <Button
            android:id="@+id/ClockWise"
            android:layout_width="wrap_content"
            android:layout_height="50dp"
            android:layout_marginTop="25dp"
            android:layout_weight="1"
            android:backgroundTint="#8BC34A"
            android:text="ClockWise"
            android:textStyle="bold" />

        <Button
            android:id="@+id/Fade"
            android:layout_width="wrap_content"
            android:layout_height="50dp"
            android:layout_marginTop="25dp"
            android:layout_weight="1"
            android:backgroundTint="#8BC34A"
            android:text="Fade"
            android:textStyle="bold" />

    </LinearLayout>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal">

        <Button
            android:id="@+id/Move"
            android:layout_width="wrap_content"
            android:layout_height="50dp"
            android:layout_marginTop="5dp"
            android:layout_weight="1"
            android:backgroundTint="#8BC34A"
            android:text="Move"
            android:textStyle="bold" />

        <Button
            android:id="@+id/Slide"
            android:layout_width="wrap_content"
            android:layout_height="50dp"
            android:layout_marginTop="5dp"
            android:layout_weight="1"
            android:backgroundTint="#8BC34A"
            android:text="Slide"
            android:textStyle="bold" />

        <Button
            android:id="@+id/Zoom"
            android:layout_width="wrap_content"
            android:layout_height="50dp"
            android:layout_marginTop="5dp"
            android:layout_weight="1"
            android:backgroundTint="#8BC34A"
            android:text="Zoom"
            android:textStyle="bold" />
    </LinearLayout>

    <Button
        android:id="@+id/StopAnimation"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="5dp"
        android:backgroundTint="#F44336"
        android:text="Stop Animation"
        android:textStyle="bold" />

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal"></LinearLayout>

</LinearLayout>
```
## Blink:
```
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android">
    <alpha android:fromAlpha="0.0"
        android:toAlpha="1.0"
        android:interpolator="@android:anim/accelerate_interpolator"
        android:duration="500"
        android:repeatMode="reverse"
        android:repeatCount="infinite"/>
</set>
```
## Rotate:
```
<?xml version="1.0" encoding="utf-8"?>
<set
    xmlns:android="http://schemas.android.com/apk/res/android">
    <rotate
        android:duration="6000"
        android:fromDegrees="0"
        android:pivotX="50%"
        android:pivotY="50%"
        android:toDegrees="360" />

    <rotate
        android:duration="6000"
        android:fromDegrees="360"
        android:pivotX="50%"
        android:pivotY="50%"
        android:startOffset="5000"
        android:toDegrees="0" />

</set>
```
## Fade:
```
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android"
    android:interpolator="@android:anim/accelerate_interpolator">

    <!-- duration is the time for which animation will work-->
    <alpha
        android:duration="1000"
        android:fromAlpha="0"
        android:toAlpha="1" />

    <alpha
        android:duration="1000"
        android:fromAlpha="1"
        android:startOffset="2000"
        android:toAlpha="0" />

</set>
```
## Move:
```
<?xml version="1.0" encoding="utf-8"?>
<set
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:interpolator="@android:anim/linear_interpolator"
    android:fillAfter="true">

    <translate
        android:fromXDelta="0%p"
        android:toXDelta="75%p"
        android:duration="700" />
</set>
```
## Slide: 
```
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android"
    android:fillAfter="true" >
    <scale
        android:duration="500"
        android:fromXScale="1.0"
        android:fromYScale="1.0"
        android:interpolator="@android:anim/linear_interpolator"
        android:toXScale="1.0"
        android:toYScale="0.0" />
</set>
```
## Zoom:
```
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android"
    android:fillAfter="true" >

    <scale
        android:interpolator="@android:anim/linear_interpolator"
        android:duration = "1000"
        android:fromXScale = "1"
        android:fromYScale = "1"
        android:pivotX = "50%"
        android:pivotY = "50%"
        android:toXScale = "2"
        android:toYScale = "2"/>
</set>
```

## OUTPUT

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/56ed0354-2f00-455e-893a-052339ae9f2b" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/f0779657-186b-47b8-945d-9a0eb4c76827" />
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/c66debfc-ee05-4a21-aab2-a3002f15fe86" />
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/d2e37ff6-4c52-48d1-ac8a-98352821cd78" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/82a9886a-4476-417c-9376-1ebe671db849" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/75ea8c6e-9e2b-4232-b17e-5ae2d03ca967" />
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/bb2d8d90-9434-4989-a8d7-79c530db3834" />

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/667897cc-0b2e-4441-ab4a-8d1eabebfe19" />
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/d7330b11-2d9b-43e3-810d-5bcc1532fb22" />

## RESULT
The application is developed successfully to perform Blink, Move, Fade, Clockwise, Zoom and Slide animations on an ImageView using Android Studio.
