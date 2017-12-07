# .JAVA
    import android.os.Bundle;
    import android.support.v7.app.AppCompatActivity;
    import android.view.View;
    import android.widget.Button;
    import android.widget.EditText;
    import android.widget.TextView;


    public class MainActivity extends AppCompatActivity implements View.OnClickListener {

    private EditText height;
    private EditText weight;
    private Button hitung;
    private Button ideal;
    private Button bbmi;
    float bmi = 0;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        height = (EditText) findViewById(R.id.height);
        weight = (EditText) findViewById(R.id.weight);
        hitung = (Button) findViewById(R.id.calc);

        hitung.setOnClickListener(this);
    }
        bbmi = (Button) findViewById(R.id.bmi);
        ideal = (Button) findViewById(R.id.ideal);

        bbmi.setOnClickListener(this);
        ideal.setOnClickListener(this);

        Intent intentBMI = this.getIntent();
        bmi = intentBMI.getFloatExtra("bmi", 0);
    }

    @Override
    public void onClick(View v) {
        Intent i = new Intent(this, OutputBMI.class);

        i.putExtra("height", height.getText().toString());
        i.putExtra("weight", weight.getText().toString());

        startActivity(i);
        switch (v.getId()){
            case R.id.bmi:
                Intent b = new Intent(this, InputBMI.class);
                startActivity(b);
                break;
            case R.id.ideal:
                Intent i = new Intent(this, Ideal.class);
                i.putExtra("bmi", bmi);
                startActivity(i);
                break;
          }
      }
  }

# Layout
    android:layout_height="match_parent"
    android:orientation="vertical">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:paddingTop="20dp"
        android:orientation="horizontal">

        <TextView
            android:layout_width="42dp"
            android:layout_height="wrap_content"
            android:layout_gravity="center_horizontal"
            android:layout_marginTop="50dp"
            android:layout_weight="1"
            android:gravity="center_horizontal"
            android:text="Berat"
            android:textSize="25sp" />

        <EditText
            android:id="@+id/weight"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center_horizontal"
            android:layout_marginTop="10dp"
            android:layout_weight="1"
            android:ems="6"
            android:inputType="number|numberDecimal"
            android:textSize="20sp" />
    </LinearLayout>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal">

        <TextView
            android:layout_width="44dp"
            android:layout_height="wrap_content"
            android:layout_gravity="center_horizontal"
            android:layout_marginTop="50dp"
            android:layout_weight="1"
            android:gravity="center_horizontal"
            android:text="Tinggi"
            android:textSize="25sp" />

        <EditText
            android:id="@+id/height"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center_horizontal"
            android:layout_marginTop="10dp"
            android:layout_weight="1"
            android:ems="6"
            android:inputType="number|numberDecimal"
            android:textSize="20sp" />
    </LinearLayout>

    <Button
        android:id="@+id/calc"
        android:id="@+id/bmi"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center_horizontal"
        @ -71,6 +15,14 @@
        android:text="hitung BMI"
        />


    <Button
        android:id="@+id/ideal"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center_horizontal"
        android:layout_marginTop="10dp"
        android:onClick="calculateBMI"
        android:text="hitung Berat Ideal"
        />

   </LinearLayout>

# Menghitung Berat Ideal
     protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        height = (EditText) findViewById(R.id.height);
        weight = (EditText) findViewById(R.id.weight);
        hitung = (Button) findViewById(R.id.calc);

        hitung.setOnClickListener(this);
    }
        bbmi = (Button) findViewById(R.id.bmi);
        ideal = (Button) findViewById(R.id.ideal);

        bbmi.setOnClickListener(this);
        ideal.setOnClickListener(this);

        Intent intentBMI = this.getIntent();
        bmi = intentBMI.getFloatExtra("bmi", 0);
    }

# Hasil Berat Ideal
        public void onClick(View v) {
        Intent i = new Intent(this, OutputBMI.class);

        i.putExtra("height", height.getText().toString());
        i.putExtra("weight", weight.getText().toString());

        startActivity(i);
        switch (v.getId()){
            case R.id.bmi:
                Intent b = new Intent(this, InputBMI.class);
                startActivity(b);
                break;
            case R.id.ideal:
                Intent i = new Intent(this, Ideal.class);
                i.putExtra("bmi", bmi);
                startActivity(i);
                break;
          }
      }
  }

# Change Minor V2.1
## .JAVA
### Ideal.java
       package com.example.gpramasita.aplikasikebugaran;

       import android.content.Intent;
       import android.os.Bundle;
       import android.support.annotation.Nullable;
       import android.support.v7.app.AppCompatActivity;
       import android.view.View;
       import android.widget.Button;
       import android.widget.EditText;
       import android.widget.RadioButton;
       import android.widget.RadioGroup;
       import android.widget.TextView;

      
       public class Ideal extends AppCompatActivity implements View.OnClickListener {
         private EditText height;
         private TextView result;
         private String idealLabel = "";
         private Button calc;
         private RadioButton rbPria;
         private RadioButton rbWanita;
         private RadioGroup rgGender;
         private RadioButton rbTerpilih;
         private String gender;

        @Override
        protected void onCreate(@Nullable Bundle savedInstanceState) {
          super.onCreate(savedInstanceState);
          setContentView(R.layout.ideal);

          height = (EditText) findViewById(R.id.height);
          result = (TextView) findViewById(R.id.result);
          calc = (Button) findViewById(R.id.calc);
          rbPria = (RadioButton) findViewById(R.id.rbpria);
          rbWanita = (RadioButton) findViewById(R.id.rbWanita);
          rgGender = (RadioGroup) findViewById(R.id.rgGender);

          calc.setOnClickListener(this);

          }

        @Override
        public void onClick(View v) {
           Intent dariMain = getIntent();
           float bmi = dariMain.getFloatExtra("bmi", 0);

          String heightStr = height.getText().toString();
          if (heightStr != null && !"".equals(heightStr)
                && bmi != 0  &&  !"".equals(bmi)) {
            float heightValue = Float.parseFloat(heightStr);
            float bmii = bmi;
            float ideal = 0;
            int selectedId = rgGender.getCheckedRadioButtonId();

                   this.rbTerpilih = (RadioButton) findViewById(selectedId);
            //            gender = this.rbTerpilih.getText().toString();


              if (rbPria.isChecked()){
                ideal = (heightValue - 100) - (((heightValue - 100)/100) * 10);



            }else if(rbWanita.isChecked()){
                ideal = (heightValue - 100) - (((heightValue - 100)/100) * 15);

               }
               idealLabel = "berat ideal anda adalah " + ideal + " kg";
               result.setText(idealLabel);
        //            float ideal = (heightValue - 100) - (((heightValue - 100)/100) * 10);
        //
        //            idealLabel = "berat ideal anda adalah " + ideal + " kg";
        //            result.setText(idealLabel);
                 }
               }

        //    public void calculateIdeal(View v) {
        //        String nama = intentDariInput.getStringExtra("nama");
        //        String heightStr = height.getText().toString();
        //        String weightStr = weight.getText().toString();
        //
        //        if (heightStr != null && !"".equals(heightStr)
        //                && weightStr != null  &&  !"".equals(weightStr)) {
        //            float heightValue = Float.parseFloat(heightStr) / 100;
        //            float weightValue = Float.parseFloat(weightStr);
        //
        //            float ideal = weightValue / (heightValue * heightValue);
        //
        //            displayIdeal(ideal);
        //        }
        //    }

        //        private void displayIdeal(float ideal) {
        //            String bmiLabel = "";
        //
        //        if (Float.compare(ideal, 15f) <= 0) {
        //                bmiLabel = "Sangat Sangat Kurus \n\n Rekomendasi: Perbanyak konsumsi protein hewani dan serat";
        //        } else if (Float.compare(ideal, 15f) > 0  &&  Float.compare(ideal, 16f) <= 0) {
        //                bmiLabel = "Sangat Kurus \n\n Rekomendasi: Perbanyak konsumsi protein hewani dan serat";
        //        } else if (Float.compare(ideal, 16f) > 0  &&  Float.compare(bmi, 18.5f) <= 0) {
        //                bmiLabel = "Kurus \n\n Rekomendasi: Perbanyak konsumsi protein hewani dan serat";
        //        } else if (Float.compare(ideal, 18.5f) > 0  &&  Float.compare(bmi, 25f) <= 0) {
        //                bmiLabel = "Normal \n\n Rekomendasi: Pertahankan konsumsi protein hewani dan serat";
        //        } else if (Float.compare(ideal, 25f) > 0  &&  Float.compare(bmi, 30f) <= 0) {
        //               bmiLabel = "Gemuk \n\n Rekomendasi: Kurangi konsumsi protein hewani dan perbanyak serat";
        //        } else if (Float.compare(bmi, 30f) > 0  &&  Float.compare(bmi, 35f) <= 0) {
        //          bmiLabel = "Obesitas Tingkat I \n\n Rekomendasi: Kurangi konsumsi protein hewani dan perbanyak serat";
        //        } else if (Float.compare(bmi, 35f) > 0  &&  Float.compare(bmi, 40f) <= 0) {
        //        bmiLabel = "Obesitas Tingkat II \n\n Rekomendasi: Kurangi konsumsi protein hewani dan perbanyak serat";
        //        } else {
        //        bmiLabel = "Obesitas Tingkat III \n\n Rekomendasi: Kurangi konsumsi protein hewani dan perbanyak serat";
        //            }

        //            bmiLabel = "berat ideal anda adalah "ideal+ " kg";
        //            result.setText(bmiLabel);
        //        }
                }

### InputBMI.java
    package com.example.gpramasita.aplikasikebugaran;

    import android.content.Intent;
    import android.os.Bundle;
    import android.support.v7.app.AppCompatActivity;
    import android.view.View;
    import android.widget.Button;
    import android.widget.EditText;

    public class InputBMI extends AppCompatActivity implements View.OnClickListener {

    private EditText height;
    private EditText weight;
    private Button hitung;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.input_bmi);
        height = (EditText) findViewById(R.id.height);
        weight = (EditText) findViewById(R.id.weight);
        hitung = (Button) findViewById(R.id.calc);

        hitung.setOnClickListener(this);


    }

    @Override
    public void onClick(View v) {
        Intent i = new Intent(this, OutputBMI.class);

        i.putExtra("height", height.getText().toString());
        i.putExtra("weight", weight.getText().toString());

        startActivity(i);
     }
   }

### OutputBMI
    package com.example.gpramasita.aplikasikebugaran;

     import android.content.Intent;
     import android.os.Bundle;
     import android.support.annotation.Nullable;
     import android.support.v7.app.AppCompatActivity;
     import android.view.View;
     import android.widget.Button;
     import android.widget.TextView;

      public class OutputBMI extends AppCompatActivity implements View.OnClickListener {
      private TextView result;
      private Button btHome;
      float bmi;

      @Override
      protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.output_bmi);

        result = (TextView) findViewById(R.id.result);

        Intent intentDariInput = getIntent();

        String height = intentDariInput.getStringExtra("height");
        String weight = intentDariInput.getStringExtra("weight");

        String weightStr = weight;
        String heightStr = height;

        if (heightStr != null && !"".equals(heightStr)
                && weightStr != null && !"".equals(weightStr)) {
            float heightValue = Float.parseFloat(heightStr) / 100;
            float weightValue = Float.parseFloat(weightStr);

            bmi = weightValue / (heightValue * heightValue);

            displayBMI(bmi);

        }

        btHome = (Button) this.findViewById(R.id.btHome);

        btHome.setOnClickListener(this);
    }

    private void displayBMI(float bmi) {
        String bmiLabel = "";

        if (Float.compare(bmi, 15f) <= 0) {
            bmiLabel = "Sangat Sangat Kurus \n\n Rekomendasi: Perbanyak konsumsi protein hewani dan serat";
        } else if (Float.compare(bmi, 15f) > 0  &&  Float.compare(bmi, 16f) <= 0) {
            bmiLabel = "Sangat Kurus \n\n Rekomendasi: Perbanyak konsumsi protein hewani dan serat";
        } else if (Float.compare(bmi, 16f) > 0  &&  Float.compare(bmi, 18.5f) <= 0) {
            bmiLabel = "Kurus \n\n Rekomendasi: Perbanyak konsumsi protein hewani dan serat";
        } else if (Float.compare(bmi, 18.5f) > 0  &&  Float.compare(bmi, 25f) <= 0) {
            bmiLabel = "Normal \n\n Rekomendasi: Pertahankan konsumsi protein hewani dan serat";
        } else if (Float.compare(bmi, 25f) > 0  &&  Float.compare(bmi, 30f) <= 0) {
            bmiLabel = "Gemuk \n\n Rekomendasi: Kurangi konsumsi protein hewani dan perbanyak serat";
        } else if (Float.compare(bmi, 30f) > 0  &&  Float.compare(bmi, 35f) <= 0) {
            bmiLabel = "Obesitas Tingkat I \n\n Rekomendasi: Kurangi konsumsi protein hewani dan perbanyak serat";
        } else if (Float.compare(bmi, 35f) > 0  &&  Float.compare(bmi, 40f) <= 0) {
            bmiLabel = "Obesitas Tingkat II \n\n Rekomendasi: Kurangi konsumsi protein hewani dan perbanyak serat";
        } else {
            bmiLabel = "Obesitas Tingkat III \n\n Rekomendasi: Kurangi konsumsi protein hewani dan perbanyak serat";
        }
        bmiLabel = bmi+ "\n\n" + bmiLabel;
        result.setText(bmiLabel);
    }

    @Override
    public void onClick(View v) {
        Intent i = new Intent(this, MainActivity.class);
        i.putExtra("bmi", bmi);
        startActivity(i);
    }
   }

## Layout
### ideal.xml
    <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/activity_main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">


    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:paddingTop="20dp"
        android:orientation="horizontal">

        <TextView
            android:layout_width="42dp"
            android:layout_height="wrap_content"
            android:layout_gravity="center_horizontal"
            android:layout_marginTop="50dp"
            android:layout_weight="1"
            android:gravity="center_horizontal"
            android:text="Tinggi"
            android:textSize="25sp" />

        <EditText
            android:id="@+id/height"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center_horizontal"
            android:layout_marginTop="10dp"
            android:layout_weight="1"
            android:ems="6"
            android:inputType="number|numberDecimal"
            android:textSize="20sp" />
    </LinearLayout>
    <RadioGroup
        android:id="@+id/rgGender"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:paddingTop="10dp"
        android:paddingBottom="10dp"
        android:orientation="horizontal"
        android:gravity="center"
        >

        <RadioButton
            android:id="@+id/rbWanita"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Wanita"
            android:paddingRight="50dp"/>

        <RadioButton
                android:id="@+id/rbpria"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Pria" />


    </RadioGroup>
    <Button
        android:id="@+id/calc"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center_horizontal"
        android:layout_marginTop="10dp"
        android:onClick="calculateBMI"
        android:text="hitung berat ideal"
        />

    <TextView
        android:id="@+id/result"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_gravity="center_horizontal"
        android:layout_weight="1"
        android:gravity="center_horizontal"
        android:paddingTop="25dp"
        android:textSize="20sp" />

   </LinearLayout>

### Input_BMI.xml
    LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/activity_main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:paddingTop="20dp"
        android:orientation="horizontal">

        <TextView
            android:layout_width="42dp"
            android:layout_height="wrap_content"
            android:layout_gravity="center_horizontal"
            android:layout_marginTop="50dp"
            android:layout_weight="1"
            android:gravity="center_horizontal"
            android:text="Berat"
            android:textSize="25sp" />

        <EditText
            android:id="@+id/weight"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center_horizontal"
            android:layout_marginTop="10dp"
            android:layout_weight="1"
            android:ems="6"
            android:inputType="number|numberDecimal"
            android:textSize="20sp" />
    </LinearLayout>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal">

        <TextView
            android:layout_width="44dp"
            android:layout_height="wrap_content"
            android:layout_gravity="center_horizontal"
            android:layout_marginTop="50dp"
            android:layout_weight="1"
            android:gravity="center_horizontal"
            android:text="Tinggi"
            android:textSize="25sp" />

        <EditText
            android:id="@+id/height"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center_horizontal"
            android:layout_marginTop="10dp"
            android:layout_weight="1"
            android:ems="6"
            android:inputType="number|numberDecimal"
            android:textSize="20sp" />
    </LinearLayout>

    <Button
        android:id="@+id/calc"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center_horizontal"
        android:layout_marginTop="10dp"
        android:onClick="calculateBMI"
        android:text="hitung BMI"
        />

    </LinearLayout>
### Output_BMI.xml
    <LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

        <TextView
            android:id="@+id/result"
            android:layout_width="match_parent"
            android:layout_height="366dp"
            android:layout_gravity="center_horizontal"
            android:layout_marginTop="35dp"
            android:layout_weight="1"
            android:gravity="center_horizontal"
            android:textSize="20sp" />

        <Button
            android:id="@+id/btHome"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Home"
            android:layout_gravity="right"
            />

      </LinearLayout>

## Change Minor V2.2
     <TextView
        android:id="@+id/result"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_gravity="center_horizontal"
        android:layout_weight="1"
        android:gravity="center_horizontal"
        android:paddingTop="25dp"
        android:textSize="20sp" />

     </LinearLayout>