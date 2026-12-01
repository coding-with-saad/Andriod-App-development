# Android Java & XML --- Revision Notes

> Beginner-friendly notes for revising core Android concepts. Examples
> use Java and XML.
>
> **Topics:** Adapter, Listener, Intent, Service, Broadcast Receiver,
> ListView, GridView, Resource Qualifiers, Constraints, LinearLayout,
> RelativeLayout, ConstraintLayout, and YOLO Mode.

------------------------------------------------------------------------

## 1. Big Picture: Categories

  -----------------------------------------------------------------------
  Category                Concepts                Main purpose
  ----------------------- ----------------------- -----------------------
  Data display            Adapter, ListView,      Show collections of
                          GridView                data on screen

  Event handling          Listener                Respond to user actions

  App communication       Intent                  Request an action or
                                                  communicate between
                                                  Android components

  Background/system       Service, Broadcast      Run ongoing work or
  components              Receiver                receive system/app
                                                  events

  UI arrangement          LinearLayout,           Position views on a
                          RelativeLayout,         screen
                          ConstraintLayout,       
                          Constraints             

  Device-specific         Resource Qualifiers     Select suitable
  resources                                       resources for device
                                                  configuration

  Other term              YOLO Mode               Not a standard Android
                                                  Java/XML component;
                                                  meaning depends on
                                                  context
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 2. Adapter

### What is an Adapter?

An **Adapter** connects a data source to a UI component. It takes data
and provides views/items that the UI can display.

Think of it as a bridge:

``` text
Data Source  →  Adapter  →  ListView / GridView
```

Example: An array contains student names. An `ArrayAdapter` supplies
those names to a `ListView`.

### Example: ArrayAdapter with ListView

**XML (`activity_main.xml`)**

``` xml
<ListView
    android:id="@+id/listView"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

**Java (`MainActivity.java`)**

``` java
ListView listView = findViewById(R.id.listView);

String[] names = {"Ali", "Ahmed", "Sara", "Hamza"};

ArrayAdapter<String> adapter = new ArrayAdapter<>(
        this,
        android.R.layout.simple_list_item_1,
        names
);

listView.setAdapter(adapter);
```

-   `names`: the data source.
-   `ArrayAdapter`: connects the array to the ListView.
-   `simple_list_item_1`: Android's built-in simple row layout.
-   `setAdapter()`: attaches the adapter to the ListView.

### Common Adapter classes

  -----------------------------------------------------------------------
  Adapter                             Purpose
  ----------------------------------- -----------------------------------
  `ArrayAdapter`                      Displays array or list data,
                                      commonly simple text rows

  `BaseAdapter`                       Base class for creating a custom
                                      adapter

  `CursorAdapter`                     Displays data from a database
                                      `Cursor`

  `SimpleAdapter`                     Maps data such as `Map` objects to
                                      views

  `SimpleCursorAdapter`               Maps Cursor columns to views;
                                      legacy API
  -----------------------------------------------------------------------

**Remember:** Adapter handles presenting data. It does not detect button
clicks; that is the job of a listener.

------------------------------------------------------------------------

## 3. Listener

### What is a Listener?

A **Listener** waits for an event and runs code when that event happens.

Example: When a user clicks a Login button, an `OnClickListener` can
respond.

### Example: OnClickListener

``` java
Button loginBtn = findViewById(R.id.loginBtn);

loginBtn.setOnClickListener(v -> {
    Toast.makeText(
            this,
            "Login button clicked",
            Toast.LENGTH_SHORT
    ).show();
});
```

### Common listeners

  -----------------------------------------------------------------------
  Listener                            Used for
  ----------------------------------- -----------------------------------
  `OnClickListener`                   A click on a View, such as a Button

  `OnLongClickListener`               A long press on a View

  `OnTouchListener`                   Touch events such as down, move,
                                      and up

  `OnItemClickListener`               Clicking an item in an AdapterView
                                      such as ListView or GridView

  `OnCheckedChangeListener`           A checked-state change, such as a
                                      CheckBox

  `OnFocusChangeListener`             A View gaining or losing focus

  `TextWatcher`                       Text changes in an EditText
  -----------------------------------------------------------------------

### Important difference

  -----------------------------------------------------------------------
  Method                              Typical use
  ----------------------------------- -----------------------------------
  `setOnClickListener()`              Click a Button or another View

  `setOnItemClickListener()`          Click an item inside a
                                      ListView/GridView
  -----------------------------------------------------------------------

**Remember:** A listener responds to an event; an adapter supplies data
for display.

------------------------------------------------------------------------

## 4. ListView and GridView

Both are older Android `AdapterView` widgets used to display collections
of items. Both use an Adapter.

### ListView

Displays items in a single vertical list.

Typical uses: - Contacts - Simple menus - A list of names

**XML**

``` xml
<ListView
    android:id="@+id/listView"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

### GridView

Displays items in rows and columns.

Typical uses: - A simple photo gallery - Product tiles - A grid of icons

**XML**

``` xml
<GridView
    android:id="@+id/gridView"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:numColumns="2"
    android:verticalSpacing="8dp"
    android:horizontalSpacing="8dp" />
```

`android:numColumns="2"` means two columns.

### ListView vs GridView

  Feature       ListView              GridView
  ------------- --------------------- ------------------------
  Arrangement   One vertical column   Rows and columns
  Typical use   Contacts, messages    Gallery, product tiles
  Adapter       Required              Required
  Scrolling     Usually vertical      Usually vertical

### What about RecyclerView?

For modern Android apps, **RecyclerView** is generally preferred for
flexible, efficient lists and grids.

-   `LinearLayoutManager`: list-style arrangement.
-   `GridLayoutManager`: grid-style arrangement.
-   `StaggeredGridLayoutManager`: staggered grid arrangement.

ListView and GridView are still useful to understand, especially in
older projects and course examples.

------------------------------------------------------------------------

## 5. Intent

### What is an Intent?

An **Intent** is a message/request Android uses to ask a component to
perform an action. It is commonly used to start an Activity or Service,
or to send a broadcast.

### Types of Intent

#### A. Explicit Intent

Specifies the exact component to open.

Example: Open `HomeActivity` from `MainActivity`.

``` java
Intent intent = new Intent(
        MainActivity.this,
        HomeActivity.class
);

startActivity(intent);
```

Typical use: navigation between Activities inside your app.

#### B. Implicit Intent

Specifies an action, rather than naming an exact component. Android
finds an app/component that can handle it.

Example: Open a web page.

``` java
Intent intent = new Intent(
        Intent.ACTION_VIEW,
        Uri.parse("https://www.google.com")
);

startActivity(intent);
```

### Passing data between Activities

**Sending Activity**

``` java
Intent intent = new Intent(
        MainActivity.this,
        HomeActivity.class
);

intent.putExtra("username", "Ali");
startActivity(intent);
```

**Receiving Activity**

``` java
String username = getIntent().getStringExtra("username");
```

### Common Intent actions

  Action                 Purpose
  ---------------------- -----------------------------------
  `ACTION_VIEW`          View/open data, such as a web URL
  `ACTION_SEND`          Share/send content to another app
  `ACTION_DIAL`          Open the dialer with a number
  `ACTION_PICK`          Pick an item from available data
  `ACTION_GET_CONTENT`   Let the user select content

**Remember:** - Explicit = exact component is specified. - Implicit = an
action is specified and Android resolves a suitable handler.

------------------------------------------------------------------------

## 6. Service

### What is a Service?

A **Service** is an Android component for work that does not require its
own user interface. It can continue work when the user is not
interacting with an Activity, subject to Android's background-execution
rules.

Example: Music playback that continues while the user views another
screen.

**Important:** A Service does **not** automatically create a separate
thread. Long-running work should use an appropriate worker thread or
asynchronous API.

### Main Service patterns

  ----------------------------------------------------------------------------
  Type/pattern            Meaning                      Example
  ----------------------- ---------------------------- -----------------------
  Started Service         Started with                 A task started by the
                          `startService()` or          app
                          `startForegroundService()`   

  Bound Service           A component binds using      Activity controls a
                          `bindService()` to interact  music service
                          with it                      

  Foreground Service      Performs noticeable work and Music playback,
                          displays a user-visible      navigation
                          notification                 
  ----------------------------------------------------------------------------

A foreground service is a service running with foreground status; it is
not a completely separate alternative to started/bound service patterns.

### Simple Service skeleton

``` java
public class MyService extends Service {

    @Override
    public int onStartCommand(
            Intent intent, int flags, int startId) {

        // Perform or schedule suitable work here.
        return START_NOT_STICKY;
    }

    @Override
    public IBinder onBind(Intent intent) {
        return null; // This example is not a bound service.
    }
}
```

Start it:

``` java
Intent intent = new Intent(this, MyService.class);
startService(intent);
```

Stop it when appropriate:

``` java
stopService(new Intent(this, MyService.class));
```

**Android version note:** Modern Android places restrictions on
background services. Foreground services require a notification and, on
newer Android versions, appropriate permissions and declared service
types. Do not use a plain Service for every long-running task; consider
WorkManager for deferrable, guaranteed work.

------------------------------------------------------------------------

## 7. Broadcast Receiver

### What is a Broadcast Receiver?

A **BroadcastReceiver** receives broadcast messages sent by Android or
apps.

Examples of events: - Battery level becomes low. - Airplane mode
changes. - A device boot event occurs. - An app sends a custom
broadcast.

A receiver should do only short work in `onReceive()`. For longer work,
schedule an appropriate job or worker.

### Two registration approaches

  -----------------------------------------------------------------------
  Approach                            Meaning
  ----------------------------------- -----------------------------------
  Manifest-declared (often called     Receiver is declared in
  static)                             `AndroidManifest.xml`

  Context-registered (often called    Receiver is registered in Java code
  dynamic)                            while the app/component is running
  -----------------------------------------------------------------------

### Example: Dynamic receiver

``` java
private final BroadcastReceiver receiver = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        Toast.makeText(
                context,
                "Airplane mode changed",
                Toast.LENGTH_SHORT
        ).show();
    }
};
```

Register it (for example, while an Activity is started):

``` java
IntentFilter filter = new IntentFilter(
        Intent.ACTION_AIRPLANE_MODE_CHANGED
);

ContextCompat.registerReceiver(
        this,
        receiver,
        filter,
        ContextCompat.RECEIVER_NOT_EXPORTED
);
```

Unregister it at the matching lifecycle point:

``` java
unregisterReceiver(receiver);
```

Use a boolean flag if registration and unregistration can happen through
multiple lifecycle paths, so you do not unregister twice.

**Important Android note:** Android restricts many manifest-declared
implicit broadcast receivers from Android 8.0 onward. Some broadcasts
have special rules. Dynamic receivers also need correct
exported/not-exported handling on newer Android versions.

------------------------------------------------------------------------

## 8. Intent vs Service vs Broadcast Receiver

These concepts are related but do different jobs.

  -----------------------------------------------------------------------
  Concept                 Main job                Example
  ----------------------- ----------------------- -----------------------
  Intent                  Carries a               Request Android to open
                          request/message         an Activity

  Service                 Performs work without   Music playback
                          its own UI              

  Broadcast Receiver      Receives broadcast      Respond to an allowed
                          events                  system broadcast
  -----------------------------------------------------------------------

An Intent can be used to start a Service or deliver a broadcast. A
BroadcastReceiver can receive a broadcast Intent.

------------------------------------------------------------------------

## 9. Resource Qualifiers

### What are Resource Qualifiers?

Resource qualifiers let Android choose the most suitable resource for
the current device configuration.

Examples: - Portrait vs landscape layout. - English vs Urdu strings. -
Light vs dark theme resources. - Different image densities. - Different
available screen widths.

### Common qualifiers

  -----------------------------------------------------------------------
  Qualifier/folder                    Purpose
  ----------------------------------- -----------------------------------
  `layout-land/`                      Layout for landscape orientation

  `layout-port/`                      Layout for portrait orientation

  `values-en/`                        English resources

  `values-ur/`                        Urdu resources

  `values-night/`                     Night-mode resources

  `drawable-hdpi/`                    High-density drawable resources

  `drawable-xhdpi/`                   Extra-high-density drawable
                                      resources

  `layout-sw600dp/`                   Layout for smallest available width
                                      of at least 600dp
  -----------------------------------------------------------------------

### Example folder structure

``` text
app/src/main/res/
│
├── layout/
│   └── activity_main.xml
│
├── layout-land/
│   └── activity_main.xml
│
├── values/
│   └── strings.xml
│
├── values-ur/
│   └── strings.xml
│
├── values-night/
│   └── colors.xml
│
└── drawable/
    └── logo.png
```

### Example: Language resources

`res/values/strings.xml`

``` xml
<resources>
    <string name="welcome">Welcome</string>
</resources>
```

`res/values-ur/strings.xml`

``` xml
<resources>
    <string name="welcome">خوش آمدید</string>
</resources>
```

In XML, reference the string:

``` xml
<TextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/welcome" />
```

Android selects the best matching resource based on the device
configuration and its resource-selection rules.

------------------------------------------------------------------------

## 10. Android Layouts

A **layout** is a `ViewGroup` that controls how child views (such as
Buttons, TextViews, and ImageViews) are arranged.

### A. LinearLayout

Arranges child views in one direction.

Two orientations: - `vertical`: one view below another. - `horizontal`:
views side by side.

**Example**

``` xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <Button
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Login" />

    <Button
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Register" />

</LinearLayout>
```

Useful attributes:

  Attribute                  Purpose
  -------------------------- ---------------------------------------------
  `android:orientation`      `vertical` or `horizontal`
  `android:gravity`          Aligns content inside the layout
  `android:layout_gravity`   Positions a child within its parent
  `android:weightSum`        Optional total weight for weighted children
  `android:layout_weight`    Divides available space among children

### B. RelativeLayout

Positions child views relative to the parent or other child views.

Common rules:

  Attribute                    Purpose
  ---------------------------- ---------------------------------------
  `layout_centerInParent`      Center child in parent
  `layout_alignParentTop`      Align child with parent's top
  `layout_alignParentBottom`   Align child with parent's bottom
  `layout_below`               Place below another view
  `layout_toEndOf`             Place at the end side of another view

**Example**

``` xml
<RelativeLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <Button
        android:id="@+id/btnLogin"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_centerInParent="true"
        android:text="Login" />

</RelativeLayout>
```

### C. ConstraintLayout

Positions views using constraints that connect a view's edges to the
parent or to other views.

It is useful for complex and responsive screen designs and can reduce
deeply nested layouts.

**Example**

``` xml
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <Button
        android:id="@+id/btnLogin"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Login"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

The start and end constraints center the Button horizontally. The top
constraint attaches it to the parent's top.

### What are Constraints?

A **constraint** is a connection that defines the position or sizing
relationship of a view.

Common ConstraintLayout attributes:

  --------------------------------------------------------------------------
  Constraint                             Meaning
  -------------------------------------- -----------------------------------
  `layout_constraintTop_toTopOf`         Top edge connects to another top
                                         edge

  `layout_constraintBottom_toBottomOf`   Bottom edge connects to another
                                         bottom edge

  `layout_constraintStart_toStartOf`     Start edge connects to another
                                         start edge

  `layout_constraintEnd_toEndOf`         End edge connects to another end
                                         edge

  `layout_constraintTop_toBottomOf`      Top edge connects to another view's
                                         bottom

  `layout_constraintStart_toEndOf`       Start edge connects to another
                                         view's end
  --------------------------------------------------------------------------

**Important:** In ConstraintLayout, a view generally needs enough
horizontal and vertical constraints to determine its position.
Constraints can target the parent or another view.

### Layout comparison

  --------------------------------------------------------------------------
  Feature           LinearLayout      RelativeLayout      ConstraintLayout
  ----------------- ----------------- ------------------- ------------------
  Main idea         One direction     Relative            Edge constraints
                                      positioning rules   

  Best for          Simple            Older               Complex responsive
                    rows/columns      relative-position   layouts
                                      layouts             

  Orientation       Yes               No                  No
  property                                                

  Can position      Not its main      Yes                 Yes
  relative to       purpose                               
  another view                                            

  Nested layouts    May be needed for May be needed       Often can be
                    complex screens                       reduced
  --------------------------------------------------------------------------

**Revision shortcut:** - LinearLayout = one direction. - RelativeLayout
= relative rules. - ConstraintLayout = connected edges/constraints.

------------------------------------------------------------------------

## 11. YOLO Mode --- Clarify the Context

**YOLO is not a standard Android Java/XML component or layout.** The
term has different meanings depending on where it appears.

### Meaning 1: YOLO in AI

YOLO stands for **You Only Look Once**. It is a family of real-time
object-detection models used in computer vision.

Example: Detecting cars, people, or bottles in an image.

### Meaning 2: YOLO Mode in coding tools

Some AI coding tools use the term **YOLO Mode** for a mode that allows
the agent to execute commands or make changes with reduced approval
prompts.

The exact permissions and risks depend on the specific tool.

If this term came from your professor's Android lecture, check the exact
slide or code context before treating either meaning as the intended
one.

------------------------------------------------------------------------

## 12. High-Value Comparison Tables

### Adapter vs Listener

  -----------------------------------------------------------------------
  Adapter                             Listener
  ----------------------------------- -----------------------------------
  Connects data to a UI component     Responds to events

  Commonly used with                  Commonly used with Buttons and
  ListView/GridView                   other Views

  Example: `setAdapter()`             Example: `setOnClickListener()`

  Data presentation                   Event handling
  -----------------------------------------------------------------------

### ListView vs GridView vs RecyclerView

  -----------------------------------------------------------------------
  Feature           ListView          GridView          RecyclerView
  ----------------- ----------------- ----------------- -----------------
  List arrangement  Yes               Not its main      Yes
                                      purpose           

  Grid arrangement  No                Yes               Yes

  Adapter-based     Yes               Yes               Yes

  Flexibility       More limited      More limited      High

  Modern            Legacy/simple     Legacy/simple     Generally
  recommendation    cases             cases             preferred
  -----------------------------------------------------------------------

### Activity vs Service vs BroadcastReceiver

  ----------------------------------------------------------------------------
  Feature           Activity             Service           BroadcastReceiver
  ----------------- -------------------- ----------------- -------------------
  Own UI screen     Yes                  No                No

  Main purpose      User                 Work without its  Receive broadcast
                    interaction/screen   own UI            events

  Example           Login screen         Music playback    Respond to a
                                                           broadcast

  Lifecycle         Activity lifecycle   Service lifecycle Short `onReceive()`
                                                           callback
  ----------------------------------------------------------------------------

### Explicit vs Implicit Intent

  Explicit Intent                Implicit Intent
  ------------------------------ ------------------------------------------
  Names a specific component     Specifies an action/data
  Example: open `HomeActivity`   Example: view a website
  Common in app navigation       Common for actions handled by other apps

### LinearLayout vs RelativeLayout vs ConstraintLayout

  Layout             Easy way to remember
  ------------------ -----------------------------------------
  LinearLayout       Arrange in one direction
  RelativeLayout     Position relative to parent/other views
  ConstraintLayout   Position through constraints

------------------------------------------------------------------------

## 13. Practical Example: Student Management App

Imagine building a Student Management app. These concepts could work
together:

  App feature                           Android concept
  ------------------------------------- ------------------------------
  Login button click                    `OnClickListener`
  Open Home screen after login          Explicit Intent
  Pass student's name to Home screen    Intent extras
  Display students vertically           ListView
  Supply student names to ListView      ArrayAdapter
  Display student photos in columns     GridView
  Continue suitable ongoing work        Service / Foreground Service
  React to a system broadcast           BroadcastReceiver
  Use a different layout in landscape   Resource Qualifier
  Arrange views vertically              LinearLayout
  Position a view relative to another   RelativeLayout
  Build a complex responsive screen     ConstraintLayout

------------------------------------------------------------------------

## 14. Recommended Learning Order

1.  **Layouts:** LinearLayout → RelativeLayout → ConstraintLayout.
2.  **Listeners:** OnClickListener → OnItemClickListener → other
    listeners.
3.  **Adapter + ListView + GridView:** Learn these together.
4.  **Intent:** Explicit → Implicit → passing data.
5.  **Service + BroadcastReceiver:** Understand their purpose and
    lifecycle.
6.  **Resource Qualifiers:** Language, orientation, screen size, and
    night mode.
7.  **YOLO Mode:** Confirm which meaning your course/tool uses.

------------------------------------------------------------------------

## 15. Quick Revision Questions

Try answering these without looking at the notes:

1.  What is an Adapter, and why is it used with ListView?
2.  What is the difference between an Adapter and a Listener?
3.  What is the difference between ListView and GridView?
4.  What is the difference between `OnClickListener` and
    `OnItemClickListener`?
5.  What is an Intent?
6.  What is the difference between Explicit and Implicit Intent?
7.  How can you pass data from one Activity to another?
8.  What is a Service? Does it automatically create a background thread?
9.  What is a BroadcastReceiver?
10. What is the difference between manifest-declared and dynamically
    registered receivers?
11. What are Resource Qualifiers?
12. What does `layout-land` mean?
13. What is the difference between LinearLayout and RelativeLayout?
14. What is ConstraintLayout?
15. What is a constraint in ConstraintLayout?
16. Why is RecyclerView generally preferred for modern flexible lists?
17. Is YOLO Mode a standard Android component?

------------------------------------------------------------------------

## 16. One-Minute Revision Sheet

  -----------------------------------------------------------------------
  Term                                One-line definition
  ----------------------------------- -----------------------------------
  Adapter                             Connects data to a UI component

  Listener                            Responds to an event

  Intent                              A message/request to perform an
                                      action

  Service                             Android component for work without
                                      its own UI

  BroadcastReceiver                   Receives broadcast messages

  ListView                            Displays items in a vertical list

  GridView                            Displays items in rows and columns

  Resource Qualifier                  Selects resources for device
                                      configurations

  LinearLayout                        Arranges views in one direction

  RelativeLayout                      Positions views relative to other
                                      views or parent

  ConstraintLayout                    Positions views using constraints

  Constraint                          A connection defining a view's
                                      position/relationship

  YOLO                                AI object detection or a
                                      tool-specific coding mode; not a
                                      standard Android UI component
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## References

-   [Android Developers --- Application
    Fundamentals](https://developer.android.com/guide/components/fundamentals)
-   [Android Developers --- Intents and Intent
    Filters](https://developer.android.com/guide/components/intents-filters)
-   [Android Developers --- Services
    Overview](https://developer.android.com/develop/background-work/services)
-   [Android Developers ---
    Broadcasts](https://developer.android.com/develop/background-work/background-tasks/broadcasts)
-   [Android Developers ---
    Resources](https://developer.android.com/guide/topics/resources/providing-resources)
-   [Android Developers ---
    RecyclerView](https://developer.android.com/develop/ui/views/layout/recyclerview)
-   [Android Developers ---
    ConstraintLayout](https://developer.android.com/develop/ui/views/layout/constraint-layout)

**Study tip:** First understand the purpose of each concept, then write
its small example yourself. Do not memorize code without understanding
what each line does.
