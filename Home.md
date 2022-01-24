# EasyInsta library guide
After this guide, you will never be required to see the documentation of this library. This guide will explain everything step-by-step with examples. So let's begin with the index

## Table of contents
- [Login](#login)
- [Basic actions](#Basic-actions)
- [Direct actions](#Direct-actions)
- [Feed actions](#feed-actions)

It would be best if you see [JavaDocs]() first before diving into the guide. Anyway, let's get started


## Login
There are 2 ways of logging in. One using proxy and another using cache.

### Login with/without proxy
To log in with proxy, Pass your Instagram username and password along with proxy to the `login()` method, Like this:
```java
Instagram instagram = Instagram.login("username","password",new Proxy(Proxy.Type.HTTP,new InetSocketAddress("your_proxy_address",8080)));
```

To login without proxy, pass null as 3rd argument.
```
Instagram instagram = Instagram.login("username","password",null);
```


### Login using cache
You would not like to log in every time users run your program. But why ?.... because it will cost computation, usage limit, and time. And here, cache comes in handy. After login, you can cache that Instagram instance and can use it every time you create an Instagram object. See this **example**:
```java
Instagram instagram = Instagram.login("username","password",null);
instagram.cache(new File("path/to/cache/directory"));
```
Here, the `cache()` method will cache the current Instagram instance (overwrite existing one) in the directory provided. and to use that cache, use the `loginOrCache()` method.
**Example** :
```java
Instagram instagram = Instagram.loginOrCache(new File("path/to/cache/directory"),"username","password");
```
This method will take care of the cache. If it does not exist, it first logs in using the username and password and then creates a cache. If already exist, returns old Instagram instance without performing login. There is also `clearCache()` method to delete the old cache.


## Callbacks
Every method except a few, returns a `Task<?>` of type void, int, string, list depending on the type of method request.

```java
Task<Void> task = instagram.doSomething();
task.addOnSuccessListener(new Task.OnSuccessListener<Void>() {
    @Override
    public void onSuccess(Void value) {
        // Success
    }
}).addOnFailureListener(new Task.OnFailureListener() {
    @Override
    public void onFailed(Throwable exception) {
        // Failed
        exception.printStackTrace();
    }
});
```
You can also use only one `addOnCompleteListener()` instead of these success and failure listener.
```java
task.addOnCompleteListener(new Task.OnCompletionListener<Void>() {
    @Override
    public void onComplete(Task<Void> task) {
        if (task.isSuccessful())
            System.out.println("Success");
        else 
            task.getException().printStackTrace();
    }
});
```

## Basic actions
All the basic actions methods are present in the `Instagram.Actions` class. Let's discover some of them
```java
Instagram.Actions actions = instagram.actions();

Task<Void> acceptTask = actions.accept("x__coder__x");
Task<Void> ignoreTask = actions.ignore("x__coder__x");
Task<Void> followTask = actions.follow("x__coder__x");
Task<Void> unfollowTask = actions.unfollow("x__coder__x");
Task<Void> removeTask = actions.removeFollower("x__coder__x");
```


## Direct actions
All the basic action methods are present in the `Instagram.Direct` class. Let's discover some of them. Get that class like this:
```java
Instagram.Direct actions = instagram.getDirect("x__coder__x");
```
Here, "x__coder__x" is the username of the person on whom I want to perform direct message operations.
Now let's explore some of the methods.

#### To get last 10 messages of the chat
```java
Task<List<String>> getChatTask = actions.getChatMessages(10,null);
getChatTask.addOnSuccessListener(new Task.OnSuccessListener<List<String>>() {
    @Override
    public void onSuccess(List<String> value) {
        System.out.println(value);
    }
}).addOnFailureListener(new Task.OnFailureListener() {
    @Override
    public void onFailed(Throwable exception) {
        exception.printStackTrace();
    }
});
```
You can also pass `OnProgressListener` instead of `null` to track progress.

#### To get messages from a particular message.
This will get all the messages from the message "Hello":
```java
Task<List<String>> listTask = actions.getChatMessagesFrom("Hello",3);
```
Here, `3` is the number of times the word 'Hello' occurs. It will retrieve messages from that occurrence. If you want to fetch messages from the last occurrence, use `Instagram.FREQUENCY_FIRST` or `Instagram.FREQUENCY_ALL` for the first occurrence. If you only want to retrieve messages from a particular occurrence, pass that no. as an argument as we did here.

#### To delete last 10 messages of the chat
```java
actions.deleteMessages(10, new OnMessageActionCallback() {
    @Override
    public void onSuccess(String message) {
        System.out.println(message + "Deleted");
    }
    @Override
    public void onFailed(Exception exception) {
        exception.printStackTrace();
    }
    @Override
    public void onProgress(int percentage) {
        System.out.println("Progress is " + percentage);
    }
});
```

#### To send a direct message to a user or a group
```
Task<Void> directMessage = actions.directMessage("Hey there !");
Task<Void> groupMessage = actions.groupMessage("Hey there !","x__coder__x");
```
Here, "x__coder__x" is the admin of the group in which we want to send messages.



## Feed actions
All the feed actions methods are present in the `Instagram.Feed` class. Let's discover some of them
```java
Instagram.Feed actions = instagram.getFeed();

Task<Void> addStory = actions.addStory(new File("post.png"));
Task<Void> postTask = actions.postPhoto(new File("post.png"),"Posted using easyinsta library");
```
Currently, only these two methods are available. More methods will be there in the next release. 


