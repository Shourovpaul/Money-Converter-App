# Money-Converter-App

Content is user-generated and unverified.
// ==================== MainActivity.kt ====================
package com.example.currencyconverter

import android.os.Bundle
import android.view.View
import android.widget.*
import androidx.appcompat.app.AppCompatActivity
import androidx.lifecycle.lifecycleScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext
import org.json.JSONObject
import java.net.URL
import java.text.SimpleDateFormat
import java.util.*

class MainActivity : AppCompatActivity() {
    
    private lateinit var etAmount: EditText
    private lateinit var spinnerFrom: Spinner
    private lateinit var spinnerTo: Spinner
    private lateinit var btnConvert: Button
    private lateinit var btnSwap: ImageButton
    private lateinit var tvResult: TextView
    private lateinit var tvRate: TextView
    private lateinit var tvLastUpdate: TextView
    private lateinit var progressBar: ProgressBar
    private lateinit var btnViewRates: Button
    private lateinit var lvRates: ListView
    private lateinit var layoutConverter: LinearLayout
    private lateinit var layoutRates: LinearLayout
    private lateinit var btnBackToConverter: Button
    
    private var exchangeRates: Map<String, Double> = emptyMap()
    
    private val currencies = listOf(
        Currency("USD", "US Dollar", "$"),
        Currency("EUR", "Euro", "€"),
        Currency("GBP", "British Pound", "£"),
        Currency("JPY", "Japanese Yen", "¥"),
        Currency("AUD", "Australian Dollar", "A$"),
        Currency("CAD", "Canadian Dollar", "C$"),
        Currency("CHF", "Swiss Franc", "Fr"),
        Currency("CNY", "Chinese Yuan", "¥"),
        Currency("INR", "Indian Rupee", "₹"),
        Currency("BDT", "Bangladeshi Taka", "৳")
    )
    
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        
        initViews()
        setupSpinners()
        setupListeners()
        fetchExchangeRates()
    }
    
    private fun initViews() {
        etAmount = findViewById(R.id.etAmount)
        spinnerFrom = findViewById(R.id.spinnerFrom)
        spinnerTo = findViewById(R.id.spinnerTo)
        btnConvert = findViewById(R.id.btnConvert)
        btnSwap = findViewById(R.id.btnSwap)
        tvResult = findViewById(R.id.tvResult)
        tvRate = findViewById(R.id.tvRate)
        tvLastUpdate = findViewById(R.id.tvLastUpdate)
        progressBar = findViewById(R.id.progressBar)
        btnViewRates = findViewById(R.id.btnViewRates)
        lvRates = findViewById(R.id.lvRates)
        layoutConverter = findViewById(R.id.layoutConverter)
        layoutRates = findViewById(R.id.layoutRates)
        btnBackToConverter = findViewById(R.id.btnBackToConverter)
    }
    
    private fun setupSpinners() {
        val adapter = ArrayAdapter(
            this,
            android.R.layout.simple_spinner_item,
            currencies.map { "${it.code} - ${it.name}" }
        )
        adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item)
        
        spinnerFrom.adapter = adapter
        spinnerTo.adapter = adapter
        
        spinnerFrom.setSelection(0) // USD
        spinnerTo.setSelection(1) // EUR
    }
    
    private fun setupListeners() {
        btnConvert.setOnClickListener {
            convertCurrency()
        }
        
        btnSwap.setOnClickListener {
            val fromPosition = spinnerFrom.selectedItemPosition
            spinnerFrom.setSelection(spinnerTo.selectedItemPosition)
            spinnerTo.setSelection(fromPosition)
        }
        
        btnViewRates.setOnClickListener {
            showRatesView()
        }
        
        btnBackToConverter.setOnClickListener {
            showConverterView()
        }
    }
    
    private fun fetchExchangeRates() {
        lifecycleScope.launch {
            progressBar.visibility = View.VISIBLE
            btnConvert.isEnabled = false
            
            try {
                val rates = withContext(Dispatchers.IO) {
                    val url = "https://api.exchangerate-api.com/v4/latest/USD"
                    val response = URL(url).readText()
                    val json = JSONObject(response)
                    val ratesJson = json.getJSONObject("rates")
                    
                    val ratesMap = mutableMapOf<String, Double>()
                    currencies.forEach { currency ->
                        if (ratesJson.has(currency.code)) {
                            ratesMap[currency.code] = ratesJson.getDouble(currency.code)
                        }
                    }
                    ratesMap
                }
                
                exchangeRates = rates
                updateLastUpdateTime()
                btnConvert.isEnabled = true
                Toast.makeText(this@MainActivity, "Rates updated successfully", Toast.LENGTH_SHORT).show()
                
            } catch (e: Exception) {
                Toast.makeText(this@MainActivity, "Error fetching rates: ${e.message}", Toast.LENGTH_LONG).show()
            } finally {
                progressBar.visibility = View.GONE
            }
        }
    }
    
    private fun convertCurrency() {
        val amountStr = etAmount.text.toString()
        if (amountStr.isEmpty()) {
            Toast.makeText(this, "Please enter an amount", Toast.LENGTH_SHORT).show()
            return
        }
        
        if (exchangeRates.isEmpty()) {
            Toast.makeText(this, "Exchange rates not loaded yet", Toast.LENGTH_SHORT).show()
            return
        }
        
        val amount = amountStr.toDoubleOrNull()
        if (amount == null) {
            Toast.makeText(this, "Invalid amount", Toast.LENGTH_SHORT).show()
            return
        }
        
        val fromCurrency = currencies[spinnerFrom.selectedItemPosition]
        val toCurrency = currencies[spinnerTo.selectedItemPosition]
        
        val fromRate = exchangeRates[fromCurrency.code] ?: 1.0
        val toRate = exchangeRates[toCurrency.code] ?: 1.0
        
        val amountInUSD = amount / fromRate
        val result = amountInUSD * toRate
        
        tvResult.text = String.format("%.2f %s", result, toCurrency.symbol)
        tvResult.visibility = View.VISIBLE
        
        val exchangeRate = toRate / fromRate
        tvRate.text = String.format("1 %s = %.4f %s", fromCurrency.code, exchangeRate, toCurrency.code)
        tvRate.visibility = View.VISIBLE
    }
    
    private fun updateLastUpdateTime() {
        val dateFormat = SimpleDateFormat("MMM dd, yyyy HH:mm", Locale.getDefault())
        tvLastUpdate.text = "Last updated: ${dateFormat.format(Date())}"
    }
    
    private fun showRatesView() {
        layoutConverter.visibility = View.GONE
        layoutRates.visibility = View.VISIBLE
        
        val ratesList = currencies.map { currency ->
            val rate = exchangeRates[currency.code] ?: 0.0
            RateItem(currency.code, currency.name, rate)
        }
        
        val adapter = RatesAdapter(this, ratesList)
        lvRates.adapter = adapter
    }
    
    private fun showConverterView() {
        layoutRates.visibility = View.GONE
        layoutConverter.visibility = View.VISIBLE
    }
    
    data class Currency(val code: String, val name: String, val symbol: String)
    data class RateItem(val code: String, val name: String, val rate: Double)
}

// ==================== RatesAdapter.kt ====================
package com.example.currencyconverter

import android.content.Context
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import android.widget.BaseAdapter
import android.widget.TextView

class RatesAdapter(
    private val context: Context,
    private val rates: List<MainActivity.RateItem>
) : BaseAdapter() {
    
    override fun getCount(): Int = rates.size
    override fun getItem(position: Int): Any = rates[position]
    override fun getItemId(position: Int): Long = position.toLong()
    
    override fun getView(position: Int, convertView: View?, parent: ViewGroup?): View {
        val view = convertView ?: LayoutInflater.from(context)
            .inflate(R.layout.item_rate, parent, false)
        
        val rate = rates[position]
        
        val tvCode = view.findViewById<TextView>(R.id.tvCurrencyCode)
        val tvName = view.findViewById<TextView>(R.id.tvCurrencyName)
        val tvRate = view.findViewById<TextView>(R.id.tvRateValue)
        
        tvCode.text = rate.code
        tvName.text = rate.name
        tvRate.text = String.format("%.4f", rate.rate)
        
        return view
    }
}

// ==================== activity_main.xml ====================
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#F0F4FF">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="16dp">

        <!-- Header -->
        <TextView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Currency Converter Pro"
            android:textSize="28sp"
            android:textStyle="bold"
            android:textColor="#1E3A8A"
            android:gravity="center"
            android:layout_marginTop="16dp"
            android:layout_marginBottom="8dp"/>

        <TextView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Real-time exchange rates"
            android:textSize="14sp"
            android:textColor="#64748B"
            android:gravity="center"
            android:layout_marginBottom="24dp"/>

        <!-- Converter Layout -->
        <LinearLayout
            android:id="@+id/layoutConverter"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="vertical"
            android:background="@android:color/white"
            android:padding="20dp"
            android:elevation="4dp">

            <!-- Amount Input -->
            <TextView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Amount"
                android:textSize="14sp"
                android:textColor="#374151"
                android:textStyle="bold"
                android:layout_marginBottom="8dp"/>

            <EditText
                android:id="@+id/etAmount"
                android:layout_width="match_parent"
                android:layout_height="56dp"
                android:hint="Enter amount"
                android:inputType="numberDecimal"
                android:textSize="18sp"
                android:padding="12dp"
                android:background="@drawable/edit_text_background"
                android:layout_marginBottom="16dp"/>

            <!-- From Currency -->
            <TextView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="From"
                android:textSize="14sp"
                android:textColor="#374151"
                android:textStyle="bold"
                android:layout_marginBottom="8dp"/>

            <Spinner
                android:id="@+id/spinnerFrom"
                android:layout_width="match_parent"
                android:layout_height="56dp"
                android:background="@drawable/spinner_background"
                android:padding="12dp"
                android:layout_marginBottom="16dp"/>

            <!-- Swap Button -->
            <ImageButton
                android:id="@+id/btnSwap"
                android:layout_width="56dp"
                android:layout_height="56dp"
                android:layout_gravity="center"
                android:src="@android:drawable/ic_menu_rotate"
                android:background="@drawable/swap_button_background"
                android:contentDescription="Swap currencies"
                android:layout_marginBottom="16dp"/>

            <!-- To Currency -->
            <TextView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="To"
                android:textSize="14sp"
                android:textColor="#374151"
                android:textStyle="bold"
                android:layout_marginBottom="8dp"/>

            <Spinner
                android:id="@+id/spinnerTo"
                android:layout_width="match_parent"
                android:layout_height="56dp"
                android:background="@drawable/spinner_background"
                android:padding="12dp"
                android:layout_marginBottom="20dp"/>

            <!-- Convert Button -->
            <Button
                android:id="@+id/btnConvert"
                android:layout_width="match_parent"
                android:layout_height="56dp"
                android:text="Convert"
                android:textSize="16sp"
                android:textStyle="bold"
                android:textColor="@android:color/white"
                android:background="@drawable/button_background"
                android:layout_marginBottom="20dp"/>

            <!-- Result -->
            <LinearLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:orientation="vertical"
                android:background="@drawable/result_background"
                android:padding="16dp"
                android:layout_marginBottom="12dp"
                android:visibility="gone">

                <TextView
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:text="Converted Amount"
                    android:textSize="12sp"
                    android:textColor="#64748B"
                    android:gravity="center"
                    android:layout_marginBottom="8dp"/>

                <TextView
                    android:id="@+id/tvResult"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:text="0.00"
                    android:textSize="32sp"
                    android:textStyle="bold"
                    android:textColor="#4F46E5"
                    android:gravity="center"
                    android:layout_marginBottom="8dp"/>

                <TextView
                    android:id="@+id/tvRate"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:text="1 USD = 0.85 EUR"
                    android:textSize="12sp"
                    android:textColor="#64748B"
                    android:gravity="center"/>
            </LinearLayout>

            <!-- Last Update -->
            <TextView
                android:id="@+id/tvLastUpdate"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:text="Last updated: --"
                android:textSize="12sp"
                android:textColor="#64748B"
                android:gravity="center"
                android:layout_marginBottom="12dp"/>

            <!-- View Rates Button -->
            <Button
                android:id="@+id/btnViewRates"
                android:layout_width="match_parent"
                android:layout_height="48dp"
                android:text="View Live Rates"
                android:textSize="14sp"
                android:textColor="#4F46E5"
                android:background="@drawable/secondary_button_background"/>

            <!-- Progress Bar -->
            <ProgressBar
                android:id="@+id/progressBar"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_gravity="center"
                android:layout_marginTop="16dp"
                android:visibility="gone"/>
        </LinearLayout>

        <!-- Rates Layout -->
        <LinearLayout
            android:id="@+id/layoutRates"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="vertical"
            android:background="@android:color/white"
            android:padding="20dp"
            android:elevation="4dp"
            android:visibility="gone">

            <TextView
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:text="Live Exchange Rates"
                android:textSize="20sp"
                android:textStyle="bold"
                android:textColor="#1E3A8A"
                android:layout_marginBottom="8dp"/>

            <TextView
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:text="Base Currency: USD"
                android:textSize="14sp"
                android:textColor="#64748B"
                android:layout_marginBottom="16dp"/>

            <ListView
                android:id="@+id/lvRates"
                android:layout_width="match_parent"
                android:layout_height="400dp"
                android:divider="@android:color/transparent"
                android:dividerHeight="8dp"
                android:layout_marginBottom="16dp"/>

            <Button
                android:id="@+id/btnBackToConverter"
                android:layout_width="match_parent"
                android:layout_height="48dp"
                android:text="Back to Converter"
                android:textSize="14sp"
                android:textColor="@android:color/white"
                android:background="@drawable/button_background"/>
        </LinearLayout>

    </LinearLayout>
</ScrollView>

// ==================== item_rate.xml ====================
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal"
    android:background="@drawable/rate_item_background"
    android:padding="16dp">

    <LinearLayout
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        android:orientation="vertical">

        <TextView
            android:id="@+id/tvCurrencyCode"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="USD"
            android:textSize="16sp"
            android:textStyle="bold"
            android:textColor="#1E3A8A"/>

        <TextView
            android:id="@+id/tvCurrencyName"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="US Dollar"
            android:textSize="12sp"
            android:textColor="#64748B"/>
    </LinearLayout>

    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:gravity="end">

        <TextView
            android:id="@+id/tvRateValue"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="1.0000"
            android:textSize="16sp"
            android:textStyle="bold"
            android:textColor="#4F46E5"/>

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="per 1 USD"
            android:textSize="10sp"
            android:textColor="#64748B"/>
    </LinearLayout>
</LinearLayout>

// ==================== Drawable Resources (Create in res/drawable/) ====================

// edit_text_background.xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android">
    <solid android:color="@android:color/white"/>
    <stroke android:width="1dp" android:color="#D1D5DB"/>
    <corners android:radius="8dp"/>
</shape>

// spinner_background.xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android">
    <solid android:color="@android:color/white"/>
    <stroke android:width="1dp" android:color="#D1D5DB"/>
    <corners android:radius="8dp"/>
</shape>

// button_background.xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android">
    <solid android:color="#4F46E5"/>
    <corners android:radius="8dp"/>
</shape>

// secondary_button_background.xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android">
    <solid android:color="#EEF2FF"/>
    <corners android:radius="8dp"/>
</shape>

// swap_button_background.xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android">
    <solid android:color="#EEF2FF"/>
    <corners android:radius="28dp"/>
</shape>

// result_background.xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android">
    <gradient
        android:startColor="#EEF2FF"
        android:endColor="#DBEAFE"
        android:angle="135"/>
    <stroke android:width="2dp" android:color="#C7D2FE"/>
    <corners android:radius="12dp"/>
</shape>

// rate_item_background.xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android">
    <solid android:color="@android:color/white"/>
    <stroke android:width="1dp" android:color="#E5E7EB"/>
    <corners android:radius="8dp"/>
</shape>

// ==================== AndroidManifest.xml (Add this permission) ====================
<uses-permission android:name="android.permission.INTERNET"/>

// ==================== build.gradle.kts (Module level - Add these dependencies) ====================
dependencies {
    implementation("androidx.core:core-ktx:1.12.0")
    implementation("androidx.appcompat:appcompat:1.6.1")
    implementation("com.google.android.material:material:1.11.0")
    implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.7.0")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")
}
