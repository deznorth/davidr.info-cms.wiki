# Authentication
- The secured API endpoints will require a `?token=<tokenString>` to work.
- This `<tokenString>` can be found by using `localStorage.getItem('<key>')` while a valid user is logged on.

## The ProtectedRoute Component
- On the front-end of my CMS, routes are protected by a custom component I made to wrap the react-router `<Route />` component.

```jsx
const PRoute = props => {
    //If the user is logged in
    if(Auth.isLoggedIn()){
        //Use as a normal route
        return <Route {...props} />
    } else {
        //Redirect to Login Page
        return <Redirect to="/" />;
    }
}
```