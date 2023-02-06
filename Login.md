```php
public function login(Request $request)
{
    $params = $request->only(['username', 'password']);

    $rs = $this->service->login($params, [], function ($entity) {
        return $entity->only(['id', 'email', 'username']);
    });

    return response()->json($rs['auth']);
}
```
- `$params = $request->only(['username', 'password']);`

We only get the exact parameters from the client