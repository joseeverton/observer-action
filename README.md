# 💡 Laravel Design Patterns: Observer + Action
Este repositório demonstra o uso dos **Design Patterns** `Observer` e `Action` em uma aplicação Laravel prática.  
A ideia é mostrar como aplicar **baixo acoplamento**, **organização de responsabilidades** e **reutilização de lógica de negócio** com um exemplo simples e didático.
---
## 🎯 Objetivo
Criar um **sistema de pedidos** onde:
- Quando um **pedido é criado**:
    - O usuário é **notificado por e-mail** (Observer)
    - O **estoque é atualizado automaticamente** (Observer)
- O processo de criação do pedido é encapsulado em uma **Action (`CreateOrderAction`)**

---

## ⚙️ Passo a passo
### 1️⃣ Criar os models e migrations
```bash
php artisan make:model Order -m
php artisan make:model Product -m
```
### 2️⃣ Definir as migrations
```php
// database/migrations/xxxx_xx_xx_create_orders_table.php
public function up()
{
    Schema::create('orders', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained();
    $table->foreignId('product_id')->constrained();
    $table->integer('quantity');
    $table->decimal('total', 8, 2);
    $table->timestamps();
});
}
```
```php
// database/migrations/xxxx_xx_xx_create_products_table.php
public function up()
{
    Schema::create('products', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->decimal('price', 8, 2);
    $table->integer('stock');
    $table->timestamps();
});
}
```
### 3️⃣ Criar a Action para criar pedidos
```bash
php artisan make:action CreateOrderAction
```
```php
// app/Actions/CreateOrderAction.php
namespace App\Actions;
use App\Models\Order;
use App\Models\Product;
use Illuminate\Support\Facades\DB;
class CreateOrderAction
{
    public function execute($userId, $productId, $quantity)
    {
        return DB::transaction(function () use ($userId, $productId, $quantity) {
            $product = Product::findOrFail($productId);
            if ($product->stock < $quantity) {
                throw new \Exception('Estoque insuficiente');
            }
            $total = $product->price * $quantity;
            $order = Order::create([
                'user_id' => $userId,
                'product_id' => $productId,
                'quantity' => $quantity,
                'total' => $total,
            ]);
            return $order;
        });
    }
}
```
### 4️⃣ Criar os Observers
```bash
php artisan make:observer OrderObserver --model=Order
```
```php
// app/Observers/OrderObserver.php
namespace App\Observers;
use App\Models\Order;
use App\Models\Product;
use Illuminate\Support\Facades\Mail;
use App\Mail\OrderCreated;
class OrderObserver
{
    public function created(Order $order)
    {
        // Notificar o usuário por e-mail
        Mail::to($order->user->email)->send(new OrderCreated($order));
        // Atualizar o estoque do produto
        $product = Product::find($order->product_id);
        $product->decrement('stock', $order->quantity);
    }
}
```
### 5️⃣ Registrar o Observer
```php
// app/Providers/EventServiceProvider.php
use App\Models\Order;
use App\Observers\OrderObserver;
public function boot()
{
    Order::observe(OrderObserver::class);
}
```
### 6️⃣ Criar a Notification: OrderCreatedNotification
```bash
php artisan make:notification OrderCreatedNotification
```
```php
// app/Notifications/OrderCreatedNotification.php
namespace App\Notifications;
use Illuminate\Bus\Queueable;
use Illuminate\Notifications\Notification;
use Illuminate\Notifications\Messages\MailMessage;
class OrderCreatedNotification extends Notification
{
    use Queueable;
    protected $order;
    public function __construct($order)
    {
        $this->order = $order;
    }
    public function via($notifiable)
    {
        return ['mail'];
    }
    public function toMail($notifiable)
    {
        return (new MailMessage)
                    ->subject('Seu pedido foi criado!')
                    ->line('Obrigado por seu pedido.')
                    ->line('Detalhes do pedido: ')
                    ->line('Produto ID: ' . $this->order->product_id)
                    ->line('Quantidade: ' . $this->order->quantity)
                    ->line('Total: $' . $this->order->total)
                    ->line('Obrigado por comprar conosco!');
    }
}
```
### 7️⃣ Criar um Controller para testar
```php
php artisan make:controller OrderController
```
```php
// app/Http/Controllers/OrderController.php
namespace App\Http\Controllers;
use App\Actions\CreateOrderAction;
use Illuminate\Http\Request;
class OrderController extends Controller
{
    protected $createOrderAction;
    public function __construct(CreateOrderAction $createOrderAction)
    {
        $this->createOrderAction = $createOrderAction;
    }
    public function store(Request $request)
    {
        $order = $this->createOrderAction->execute(
            $request->user()->id,
            $request->input('product_id'),
            $request->input('quantity')
        );
        return response()->json($order, 201);
    }
}
```
### 8️⃣ Definir a rota
```php
// routes/web.php
use App\Http\Controllers\OrderController;
Route::post('/orders', [OrderController::class, 'store']);
```
---
## 🚀 Testando
```bash
php artisan tinker
App\Models\Product::create(['name' => 'Mouse Gamer', 'stock' => 10, 'price' => 150]);
```
```bash
curl -X POST http://localhost/orders \
-H "Content-Type: application/json" \
-d '{"product_id":1,"quantity":2}'
```

---
Isso criará um pedido, enviará um e-mail de notificação e atualizará o estoque do produto automaticamente.
## 📚 Conclusão
Este exemplo ilustra como os padrões de design `Observer` e `Action` podem ser aplicados em uma aplicação Laravel para promover um código mais limpo, organizado e reutilizável.
Sinta-se à vontade para expandir este exemplo adicionando mais funcionalidades, como logs, outras notificações ou integrações com sistemas externos!
---


