## Routing in Laravel 12

Laravel 12 comes with a powerful built-in routing system, which automatically handles web requests and maps them to controllers and views. Here's how it works.

### Core Components

1. **`routes/web.php` (The Route Definitions)**
   * All web routes are defined here.
   * You can define routes using closures or point them to controller methods.
   * Example:
     ```php
     use App\Http\Controllers\HomeController;

     Route::get('/', [HomeController::class, 'index']);
     Route::get('/exercises', [ExerciseController::class, 'index']);
     ```

2. **Controllers (e.g., `app/Http/Controllers/HomeController.php`)**
   * Controllers contain the main application logic.
   * Methods inside controllers correspond to routes. When a route is matched, the associated method is executed.
   * Controller methods typically return a **view** with optional **data**:
     ```php
     namespace App\Http\Controllers;

     use Illuminate\Http\Request;

     class HomeController extends Controller
     {
         public function index()
         {
             $data = ['title' => 'Home Page'];
             return view('home', $data);
         }
     }
     ```

3. **Views (e.g., `resources/views/home.blade.php`)**
   * Views contain the HTML templates of your application.
   * Laravel uses the **Blade templating engine**.
   * Example:
     ```blade
     <!DOCTYPE html>
     <html>
     <head>
         <title>{{ $title }}</title>
     </head>
     <body>
         <h1>{{ $title }}</h1>
         <p>Welcome to the home page!</p>
     </body>
     </html>
     ```

### How a Request is Handled

1. A request hits the server (e.g., `GET /exercises`).
2. Laravel's router checks `routes/web.php` for a matching route.
3. If a route matches, the associated controller method is executed.
4. The controller method can process data, query the database, and then **return a view**.
5. The view is rendered and sent as HTML to the browser.

### How to Add a New Route

To add a new page (e.g., a "contact" page) in Laravel 12:

1. **Create a controller method** (or a new controller if needed):
    ```php
    namespace App\Http\Controllers;

    class HomeController extends Controller
    {
        public function contact()
        {
            return view('contact', ['title' => 'Contact Us']);
        }
    }
    ```

2. **Create the corresponding view** in `resources/views/contact.blade.php`:
    ```blade
    <h1>{{ $title }}</h1>
    <p>Contact form or info goes here.</p>
    ```

3. **Register the route** in `routes/web.php`:
    ```php
    Route::get('/contact', [HomeController::class, 'contact']);
    ```

---

Laravel handles all the heavy lifting of routing, controllers, and view rendering. You no longer need a custom router or manual dispatcher like in a pure PHP setup.
