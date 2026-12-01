# Ex.No:5 Develop a simple application for proximity sensor using Sensor Manager in android studio.


## AIM:
To develop a sensor application for proximity sensor using sensor manager in Android Studio.

## EQUIPMENTS REQUIRED:
Android Studio(Min.required Giraffe)

## ALGORITHM:
Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as proximitysensor and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Display process of proximitysensor in android mobile devices.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to print the process of proximitysensor in android mobile devices”.
Developed by: Abinesh A
Registeration Number : 212225240002
*/
```
### AndroidManifest.xml
```xml
   <?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <application
        android:allowBackup="true"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:fullBackupContent="@xml/backup_rules"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.Ex5Pmd">
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:windowSoftInputMode="adjustResize">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>
```
### MainActivity.java
```java
package com.example.ex_5pmd;

import android.animation.ArgbEvaluator;
import android.animation.ObjectAnimator;
import android.animation.PropertyValuesHolder;
import android.animation.ValueAnimator;
import android.content.Context;
import android.content.res.ColorStateList;
import android.hardware.Sensor;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;
import android.hardware.SensorManager;
import android.os.Bundle;
import android.view.View;
import android.widget.TextView;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;
import androidx.core.content.ContextCompat;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowCompat;
import androidx.core.view.WindowInsetsCompat;

import com.example.ex_5pmd.databinding.ActivityMainBinding;

import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.Locale;

public class MainActivity extends AppCompatActivity implements SensorEventListener {

    private ActivityMainBinding binding;
    private SensorManager sensorManager;
    private Sensor proximitySensor;

    private Boolean lastStateIsNear = null;
    private int currentCardBgColor;
    private ObjectAnimator pulseAnimator;

    private static final int MAX_LOG_ENTRIES = 8;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        WindowCompat.enableEdgeToEdge(getWindow());
        binding = ActivityMainBinding.inflate(getLayoutInflater());
        setContentView(binding.getRoot());

        ViewCompat.setOnApplyWindowInsetsListener(binding.main, (v, insets) -> {
            Insets systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom);
            return insets;
        });

        currentCardBgColor = ContextCompat.getColor(this, R.color.emerald_bg);

        initSensor();
        setupPulseAnimator();
    }

    private void initSensor() {
        sensorManager = (SensorManager) getSystemService(Context.SENSOR_SERVICE);
        if (sensorManager != null) {
            proximitySensor = sensorManager.getDefaultSensor(Sensor.TYPE_PROXIMITY);
        }

        if (proximitySensor == null) {
            Toast.makeText(this, R.string.sensor_not_available, Toast.LENGTH_LONG).show();
            showMissingSensorUI();
        } else {
            populateSensorSpecs();
        }
    }

    private void populateSensorSpecs() {
        if (proximitySensor == null) return;

        float maxRange = proximitySensor.getMaximumRange();
        String badgeText = proximitySensor.getName() + " • Max Range: " + maxRange + " cm";
        binding.tvHardwareBadgeText.setText(badgeText);
        binding.tvSpecName.setText(proximitySensor.getName());
        binding.tvSpecVendor.setText(proximitySensor.getVendor());
        binding.tvSpecMaxRange.setText(maxRange + " cm");
        binding.tvSpecResolution.setText(proximitySensor.getResolution() + " cm");
        binding.tvSpecPower.setText(proximitySensor.getPower() + " mA");
    }

    private void showMissingSensorUI() {
        binding.tvHardwareBadgeText.setText("No Proximity Sensor Detected");
        binding.tvState.setText(R.string.status_missing);
        binding.tvDistance.setText("Distance: N/A");
        binding.heroCard.setCardBackgroundColor(ContextCompat.getColor(this, R.color.card_bg_dark));
        binding.heroCard.setStrokeColor(ContextCompat.getColor(this, R.color.status_missing));
        binding.stateBadge.setCardBackgroundColor(ContextCompat.getColor(this, R.color.card_bg_dark));
        binding.stateBadge.setStrokeColor(ContextCompat.getColor(this, R.color.status_missing));

        binding.statusChip.setCardBackgroundColor(0x1AEF4444);
        binding.statusChip.setStrokeColor(ContextCompat.getColor(this, R.color.status_missing));
        binding.ivStatusDot.setImageTintList(ColorStateList.valueOf(ContextCompat.getColor(this, R.color.status_missing)));
        binding.tvStatusText.setText(R.string.status_missing);
        binding.tvStatusText.setTextColor(ContextCompat.getColor(this, R.color.status_missing));

        binding.tvSpecName.setText("N/A");
        binding.tvSpecVendor.setText("N/A");
        binding.tvSpecMaxRange.setText("N/A");
        binding.tvSpecResolution.setText("N/A");
        binding.tvSpecPower.setText("N/A");
    }

    private void setupPulseAnimator() {
        PropertyValuesHolder scaleX = PropertyValuesHolder.ofFloat(View.SCALE_X, 1.0f, 1.35f);
        PropertyValuesHolder scaleY = PropertyValuesHolder.ofFloat(View.SCALE_Y, 1.0f, 1.35f);
        PropertyValuesHolder alpha = PropertyValuesHolder.ofFloat(View.ALPHA, 0.8f, 0.2f);

        pulseAnimator = ObjectAnimator.ofPropertyValuesHolder(binding.pulseRing, scaleX, scaleY, alpha);
        pulseAnimator.setDuration(900);
        pulseAnimator.setRepeatCount(ValueAnimator.INFINITE);
        pulseAnimator.setRepeatMode(ValueAnimator.REVERSE);
    }

    @Override
    protected void onResume() {
        super.onResume();
        if (sensorManager != null && proximitySensor != null) {
            sensorManager.registerListener(this, proximitySensor, SensorManager.SENSOR_DELAY_NORMAL);
            updateStatusChip(true);
        }
    }

    @Override
    protected void onPause() {
        super.onPause();
        if (sensorManager != null && proximitySensor != null) {
            sensorManager.unregisterListener(this);
            updateStatusChip(false);
            if (pulseAnimator != null && pulseAnimator.isRunning()) {
                pulseAnimator.cancel();
            }
        }
    }

    private void updateStatusChip(boolean isActive) {
        if (proximitySensor == null) return;

        int color = ContextCompat.getColor(this, isActive ? R.color.status_active : R.color.status_paused);
        int bgColor = isActive ? 0x1A22C55E : 0x1AF59E0B;
        String statusStr = getString(isActive ? R.string.status_active : R.string.status_paused);

        binding.statusChip.setCardBackgroundColor(bgColor);
        binding.statusChip.setStrokeColor(color);
        binding.ivStatusDot.setImageTintList(ColorStateList.valueOf(color));
        binding.tvStatusText.setText(statusStr);
        binding.tvStatusText.setTextColor(color);
    }

    @Override
    public void onSensorChanged(SensorEvent event) {
        if (event.sensor.getType() != Sensor.TYPE_PROXIMITY || proximitySensor == null) {
            return;
        }

        float distance = event.values[0];
        float maxRange = proximitySensor.getMaximumRange();

        boolean isNear = distance < maxRange;
        updateUIState(isNear, distance, maxRange);
    }

    private void updateUIState(boolean isNear, float distance, float maxRange) {
        String distanceText = "Distance: " + distance + " cm";
        binding.tvDistance.setText(distanceText);

        int progressPercentage = (maxRange > 0) ? (int) Math.max(0, Math.min(100, (1.0f - (distance / maxRange)) * 100)) : (isNear ? 100 : 0);
        binding.distanceProgress.setProgress(progressPercentage);

        if (lastStateIsNear == null || lastStateIsNear != isNear) {
            lastStateIsNear = isNear;
            applyThemeTransition(isNear);
            addLogEntry(isNear ? "NEAR" : "FAR", distance);
        }
    }

    private void applyThemeTransition(boolean isNear) {
        int targetBgColor = ContextCompat.getColor(this, isNear ? R.color.crimson_bg : R.color.emerald_bg);
        int strokeColor = ContextCompat.getColor(this, isNear ? R.color.crimson_stroke : R.color.emerald_stroke);
        int accentColor = ContextCompat.getColor(this, isNear ? R.color.crimson_accent : R.color.emerald_accent);
        int badgeBgColor = isNear ? 0x30EF4444 : 0x3010B981;

        ValueAnimator colorAnim = ValueAnimator.ofObject(new ArgbEvaluator(), currentCardBgColor, targetBgColor);
        colorAnim.setDuration(400);
        colorAnim.addUpdateListener(animator -> {
            int color = (int) animator.getAnimatedValue();
            currentCardBgColor = color;
            binding.heroCard.setCardBackgroundColor(color);
        });
        colorAnim.start();

        binding.heroCard.setStrokeColor(strokeColor);
        binding.stateBadge.setCardBackgroundColor(badgeBgColor);
        binding.stateBadge.setStrokeColor(accentColor);
        binding.tvState.setText(isNear ? R.string.state_near : R.string.state_far);

        binding.ivProximityIcon.setImageTintList(ColorStateList.valueOf(accentColor));
        binding.distanceProgress.setIndicatorColor(accentColor);

        if (isNear) {
            if (pulseAnimator != null && !pulseAnimator.isRunning()) {
                pulseAnimator.start();
            }
        } else {
            if (pulseAnimator != null && pulseAnimator.isRunning()) {
                pulseAnimator.cancel();
            }
            binding.pulseRing.setScaleX(1.0f);
            binding.pulseRing.setScaleY(1.0f);
            binding.pulseRing.setAlpha(0.8f);
        }
    }

    private void addLogEntry(String state, float distance) {
        if (binding.tvEmptyLog.getVisibility() == View.VISIBLE) {
            binding.tvEmptyLog.setVisibility(View.GONE);
        }

        String timeStamp = new SimpleDateFormat("HH:mm:ss", Locale.getDefault()).format(new Date());

        TextView logItem = new TextView(this);
        logItem.setText(String.format(Locale.US, "[%s] Trigger: %s | Distance: %.1f cm", timeStamp, state, distance));
        logItem.setTextSize(12);
        logItem.setPadding(0, 8, 0, 8);

        int textColor = ContextCompat.getColor(this, "NEAR".equals(state) ? R.color.crimson_accent : R.color.emerald_accent);
        logItem.setTextColor(textColor);

        binding.logContainer.addView(logItem, 0);

        if (binding.logContainer.getChildCount() > MAX_LOG_ENTRIES) {
            binding.logContainer.removeViewAt(binding.logContainer.getChildCount() - 1);
        }
    }

    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) {
        // No-op for proximity sensor
    }
}
```
### activity_main.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@color/bg_dark"
    tools:context=".MainActivity">

    <!-- Top Header Bar -->
    <LinearLayout
        android:id="@+id/headerLayout"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:paddingHorizontal="20dp"
        android:paddingTop="16dp"
        android:paddingBottom="12dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent">

        <RelativeLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content">

            <LinearLayout
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_alignParentStart="true"
                android:layout_centerVertical="true"
                android:layout_toStartOf="@+id/statusChip"
                android:orientation="vertical">

                <TextView
                    android:id="@+id/tvHeaderTitle"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="@string/header_title"
                    android:textColor="@color/text_primary"
                    android:textSize="22sp"
                    android:textStyle="bold" />

                <TextView
                    android:id="@+id/tvHeaderSubtitle"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:layout_marginTop="2dp"
                    android:letterSpacing="0.08"
                    android:text="@string/header_subtitle"
                    android:textColor="@color/text_secondary"
                    android:textSize="11sp"
                    android:textStyle="bold" />
            </LinearLayout>

            <!-- Active / Paused Indicator Chip -->
            <com.google.android.material.card.MaterialCardView
                android:id="@+id/statusChip"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_alignParentEnd="true"
                android:layout_centerVertical="true"
                app:cardBackgroundColor="#1A22C55E"
                app:cardCornerRadius="16dp"
                app:cardElevation="0dp"
                app:strokeColor="@color/status_active"
                app:strokeWidth="1dp">

                <LinearLayout
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:gravity="center_vertical"
                    android:orientation="horizontal"
                    android:paddingHorizontal="10dp"
                    android:paddingVertical="5dp">

                    <ImageView
                        android:id="@+id/ivStatusDot"
                        android:layout_width="8dp"
                        android:layout_height="8dp"
                        android:contentDescription="Status indicator"
                        android:src="@drawable/ic_status_dot"
                        app:tint="@color/status_active" />

                    <TextView
                        android:id="@+id/tvStatusText"
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:layout_marginStart="6dp"
                        android:letterSpacing="0.05"
                        android:text="@string/status_active"
                        android:textColor="@color/status_active"
                        android:textSize="11sp"
                        android:textStyle="bold" />
                </LinearLayout>
            </com.google.android.material.card.MaterialCardView>
        </RelativeLayout>

        <!-- Hardware Badge -->
        <com.google.android.material.card.MaterialCardView
            android:id="@+id/hardwareBadge"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="12dp"
            app:cardBackgroundColor="@color/card_bg_dark"
            app:cardCornerRadius="12dp"
            app:cardElevation="0dp"
            app:strokeColor="@color/card_stroke_dark"
            app:strokeWidth="1dp">

            <TextView
                android:id="@+id/tvHardwareBadgeText"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:paddingHorizontal="12dp"
                android:paddingVertical="6dp"
                android:text="Proximity Sensor • Max Range: -- cm"
                android:textColor="@color/text_secondary"
                android:textSize="12sp"
                android:textStyle="normal" />
        </com.google.android.material.card.MaterialCardView>
    </LinearLayout>

    <!-- Scrollable Content -->
    <androidx.core.widget.NestedScrollView
        android:id="@+id/scrollView"
        android:layout_width="0dp"
        android:layout_height="0dp"
        android:fillViewport="true"
        android:overScrollMode="never"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/headerLayout">

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="vertical"
            android:paddingHorizontal="20dp"
            android:paddingBottom="24dp">

            <!-- HERO TELEMETRY CARD -->
            <com.google.android.material.card.MaterialCardView
                android:id="@+id/heroCard"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_marginTop="8dp"
                app:cardBackgroundColor="@color/emerald_bg"
                app:cardCornerRadius="24dp"
                app:cardElevation="6dp"
                app:strokeColor="@color/emerald_stroke"
                app:strokeWidth="2dp">

                <LinearLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:gravity="center_horizontal"
                    android:orientation="vertical"
                    android:paddingHorizontal="24dp"
                    android:paddingVertical="32dp">

                    <!-- Pulse Ring and Icon Container -->
                    <FrameLayout
                        android:layout_width="120dp"
                        android:layout_height="120dp"
                        android:layout_gravity="center">

                        <!-- Outer Pulse Ring -->
                        <View
                            android:id="@+id/pulseRing"
                            android:layout_width="120dp"
                            android:layout_height="120dp"
                            android:layout_gravity="center"
                            android:background="@drawable/bg_pulse_ring" />

                        <!-- Inner Icon Container -->
                        <FrameLayout
                            android:id="@+id/iconContainer"
                            android:layout_width="80dp"
                            android:layout_height="80dp"
                            android:layout_gravity="center"
                            android:background="@drawable/bg_pulse_ring">

                            <ImageView
                                android:id="@+id/ivProximityIcon"
                                android:layout_width="44dp"
                                android:layout_height="44dp"
                                android:layout_gravity="center"
                                android:contentDescription="Proximity Icon"
                                android:src="@drawable/ic_proximity"
                                app:tint="@color/emerald_accent" />
                        </FrameLayout>
                    </FrameLayout>

                    <!-- State Badge -->
                    <com.google.android.material.card.MaterialCardView
                        android:id="@+id/stateBadge"
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:layout_marginTop="20dp"
                        app:cardBackgroundColor="#3010B981"
                        app:cardCornerRadius="20dp"
                        app:cardElevation="0dp"
                        app:strokeColor="@color/emerald_accent"
                        app:strokeWidth="1dp">

                        <TextView
                            android:id="@+id/tvState"
                            android:layout_width="wrap_content"
                            android:layout_height="wrap_content"
                            android:letterSpacing="0.12"
                            android:paddingHorizontal="20dp"
                            android:paddingVertical="8dp"
                            android:text="@string/state_far"
                            android:textColor="@color/text_primary"
                            android:textSize="24sp"
                            android:textStyle="bold" />
                    </com.google.android.material.card.MaterialCardView>

                    <!-- Live Distance Readout -->
                    <TextView
                        android:id="@+id/tvDistance"
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:layout_marginTop="16dp"
                        android:letterSpacing="0.02"
                        android:text="@string/distance_placeholder"
                        android:textColor="@color/text_primary"
                        android:textSize="20sp"
                        android:textStyle="bold" />

                    <!-- Live Progress Bar Visual -->
                    <com.google.android.material.progressindicator.LinearProgressIndicator
                        android:id="@+id/distanceProgress"
                        android:layout_width="match_parent"
                        android:layout_height="6dp"
                        android:layout_marginTop="20dp"
                        android:max="100"
                        android:progress="100"
                        app:indicatorColor="@color/emerald_accent"
                        app:trackColor="#30FFFFFF"
                        app:trackCornerRadius="3dp" />
                </LinearLayout>
            </com.google.android.material.card.MaterialCardView>

            <!-- SENSOR HARDWARE SPECS CARD -->
            <com.google.android.material.card.MaterialCardView
                android:id="@+id/specsCard"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_marginTop="16dp"
                app:cardBackgroundColor="@color/card_bg_dark"
                app:cardCornerRadius="20dp"
                app:cardElevation="2dp"
                app:strokeColor="@color/card_stroke_dark"
                app:strokeWidth="1dp">

                <LinearLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:orientation="vertical"
                    android:padding="20dp">

                    <LinearLayout
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:gravity="center_vertical"
                        android:orientation="horizontal">

                        <ImageView
                            android:layout_width="20dp"
                            android:layout_height="20dp"
                            android:contentDescription="Hardware Specs Icon"
                            android:src="@drawable/ic_sensor_chip"
                            app:tint="@color/emerald_accent" />

                        <TextView
                            android:layout_width="wrap_content"
                            android:layout_height="wrap_content"
                            android:layout_marginStart="10dp"
                            android:letterSpacing="0.08"
                            android:text="@string/hardware_specs"
                            android:textColor="@color/text_primary"
                            android:textSize="13sp"
                            android:textStyle="bold" />
                    </LinearLayout>

                    <View
                        android:layout_width="match_parent"
                        android:layout_height="1dp"
                        android:layout_marginVertical="14dp"
                        android:background="@color/card_stroke_dark" />

                    <!-- Spec Rows -->
                    <TableLayout
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:stretchColumns="1">

                        <TableRow android:paddingVertical="4dp">
                            <TextView
                                android:text="Sensor Name:"
                                android:textColor="@color/text_secondary"
                                android:textSize="13sp" />

                            <TextView
                                android:id="@+id/tvSpecName"
                                android:gravity="end"
                                android:text="--"
                                android:textColor="@color/text_primary"
                                android:textSize="13sp"
                                android:textStyle="bold" />
                        </TableRow>

                        <TableRow android:paddingVertical="4dp">
                            <TextView
                                android:text="Vendor:"
                                android:textColor="@color/text_secondary"
                                android:textSize="13sp" />

                            <TextView
                                android:id="@+id/tvSpecVendor"
                                android:gravity="end"
                                android:text="--"
                                android:textColor="@color/text_primary"
                                android:textSize="13sp"
                                android:textStyle="bold" />
                        </TableRow>

                        <TableRow android:paddingVertical="4dp">
                            <TextView
                                android:text="Max Range:"
                                android:textColor="@color/text_secondary"
                                android:textSize="13sp" />

                            <TextView
                                android:id="@+id/tvSpecMaxRange"
                                android:gravity="end"
                                android:text="--"
                                android:textColor="@color/text_primary"
                                android:textSize="13sp"
                                android:textStyle="bold" />
                        </TableRow>

                        <TableRow android:paddingVertical="4dp">
                            <TextView
                                android:text="Resolution:"
                                android:textColor="@color/text_secondary"
                                android:textSize="13sp" />

                            <TextView
                                android:id="@+id/tvSpecResolution"
                                android:gravity="end"
                                android:text="--"
                                android:textColor="@color/text_primary"
                                android:textSize="13sp"
                                android:textStyle="bold" />
                        </TableRow>

                        <TableRow android:paddingVertical="4dp">
                            <TextView
                                android:text="Power Draw:"
                                android:textColor="@color/text_secondary"
                                android:textSize="13sp" />

                            <TextView
                                android:id="@+id/tvSpecPower"
                                android:gravity="end"
                                android:text="--"
                                android:textColor="@color/text_primary"
                                android:textSize="13sp"
                                android:textStyle="bold" />
                        </TableRow>
                    </TableLayout>
                </LinearLayout>
            </com.google.android.material.card.MaterialCardView>

            <!-- RECENT TRIGGER LOG CARD -->
            <com.google.android.material.card.MaterialCardView
                android:id="@+id/logCard"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_marginTop="16dp"
                app:cardBackgroundColor="@color/card_bg_dark"
                app:cardCornerRadius="20dp"
                app:cardElevation="2dp"
                app:strokeColor="@color/card_stroke_dark"
                app:strokeWidth="1dp">

                <LinearLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:orientation="vertical"
                    android:padding="20dp">

                    <LinearLayout
                        android:layout_width="wrap_content"
                        android:layout_height="wrap_content"
                        android:gravity="center_vertical"
                        android:orientation="horizontal">

                        <ImageView
                            android:layout_width="20dp"
                            android:layout_height="20dp"
                            android:contentDescription="History Icon"
                            android:src="@drawable/ic_history"
                            app:tint="@color/emerald_accent" />

                        <TextView
                            android:layout_width="wrap_content"
                            android:layout_height="wrap_content"
                            android:layout_marginStart="10dp"
                            android:letterSpacing="0.08"
                            android:text="@string/activity_log"
                            android:textColor="@color/text_primary"
                            android:textSize="13sp"
                            android:textStyle="bold" />
                    </LinearLayout>

                    <View
                        android:layout_width="match_parent"
                        android:layout_height="1dp"
                        android:layout_marginVertical="14dp"
                        android:background="@color/card_stroke_dark" />

                    <!-- Log Entries Container -->
                    <LinearLayout
                        android:id="@+id/logContainer"
                        android:layout_width="match_parent"
                        android:layout_height="wrap_content"
                        android:orientation="vertical">

                        <TextView
                            android:id="@+id/tvEmptyLog"
                            android:layout_width="match_parent"
                            android:layout_height="wrap_content"
                            android:gravity="center"
                            android:paddingVertical="12dp"
                            android:text="No proximity events recorded yet."
                            android:textColor="@color/text_tertiary"
                            android:textSize="12sp" />
                    </LinearLayout>
                </LinearLayout>
            </com.google.android.material.card.MaterialCardView>

        </LinearLayout>
    </androidx.core.widget.NestedScrollView>

</androidx.constraintlayout.widget.ConstraintLayout>
```


## OUTPUT
<img width="1535" height="863" alt="image" src="https://github.com/user-attachments/assets/2ac79bd6-dd50-445a-bd3a-b69a1b71c324" />
<img width="1535" height="862" alt="image" src="https://github.com/user-attachments/assets/6874014a-ff47-4492-9a2a-e21e565b54f7" />




## RESULT
Thus a Simple Android Application to display the details of proximity sensor using sensor manager in Android Studio is developed and executed successfully.
