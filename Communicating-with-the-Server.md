# Sending a request

Requests are written in `client.dart`. A request function is asynchronous, and returns a `Future<Response>` object. Technically, if we directly return the response without await, the function is still effectively asynchronous (so this might be redundant).

# Why do we need `InheritedClient`

You might have noticed `InheritedClient` in `actions.dart`. This is basically a state container that can be passed down widgets, so our main widget's state is inherited and passed down. This is important because we need to call login() and register() from ancestor widgets.

# Calling a request statically

Use `Client.get()` to get a static instance of `Client`.
