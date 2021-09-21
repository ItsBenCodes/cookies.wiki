Welcome to the cookies wiki!

# React Cookie
```ts
import { useCookies } from 'react-cookie';
const [cookies, setCookie] = useCookies(['User']);

function onLogin(username: string) {
  setCookie("User", username);
}


```


* [Getting Started](getting-started)