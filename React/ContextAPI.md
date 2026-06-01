# Context API

## What is it?

Context API React ka ek built-in feature hai jo components ke beech data share karne ka tarika provide karta hai without manually passing props through every intermediate component.

Isko properly samajhne ke liye pehle hame actual problem samajhni hogi jo Context API solve karta hai.

---

# What Problem Does It Solve?

Context API se pehle ek chhoti but annoying problem hoti thi.

Suppose mere paas deeply nested components hain aur mujhe parent component se sabse last wale child component ko koi prop share karna hai.

Example:

jsx <Parent value={user}>     <Child1 value={user}>         <Child2 value={user}>             <Child3 value={user} />         </Child2>     </Child1> </Parent> 

Yahan Child1 aur Child2 ka user se directly koi lena dena nahi hai.

Fir bhi unhe prop forward karna pad raha hai sirf isliye taki last child tak data pahunch sake.

Is process ko hum:

text Prop Drilling 

kehte hain.

Naam actual drilling se kaafi milta julta hai because data ek component se dusre component tak continuously "drill" hota hua niche ja raha hota hai.

---

# Another Scenario

Suppose mere app ka component tree kuch aisa hai:

text App  ├── Navbar  ├── Dashboard  │    ├── Sidebar  │    └── Profile  └── Settings 

Ab maan lo component Profile ko component Settings ki state access karni hai.

Normally hum kya karenge?

Hum state ko common parent tak lift karenge taki wo ek central point ban sake. jaise yahan par App component wo common parent hai.

Uske baad props drilling use karke state ko niche pass karenge.

Problem yahi hai.

Jitna bada application hoga:
- utni prop drilling badhegi
- code messy hoga
- maintain karna difficult hoga

---

# How Context API Solves This Problem

Context API ek shared storage ki tarah behave karta hai.

Aap ek outer context create karte ho aur uske andar (matalab context ke andar - you will found this later in this blog) jo bhi components wrapped hote hain wo directly shared data access kar sakte hain.

Ab har component ko manually props forward karne ki zarurat nahi padegi.

React automatically closest matching context provider se data fetch kar lega.

---

# Real-Life Analogy

Suppose ek school hai.

Without Context API:

text Principal → Teacher → Monitor → Student 

Har message sabke through pass hoga.

With Context API:

text Notice Board 

Jo bhi information notice board par lagi hai wo directly koi bhi padh sakta hai.

Context API bhi exactly isi tarah kaam karta hai.

---

# How To Use Context API

React Context API use karne ke 3 basic steps hote hain.

---

## Step 1 — Create Context

Sabse pehle React ko batana hota hai ki hame ek context create karna hai.

jsx import { createContext } from "react";  const ColorContext = createContext(); 

Yahan humne ColorContext naam ka ek context create kiya hai.

---

## Step 2 — Create Provider

Ab hame define karna hota hai ki kaunsa data hum share karna chahte hain.

Ye hum:

jsx Context.Provider 

ke through karte hain.

Example:

jsx const [color, setColor] = useState("#000000");  <ColorContext.Provider value={{ color, setColor }}>     <ChildComponent /> </ColorContext.Provider> 

Yahan:
- color
- setColor

dono shared data ki tarah available ho jayenge.

Ab ChildComponent aur uske nested components directly is data ko access kar sakte hain.

Chahe component 1000 levels deep hi kyu na ho.

---

## Step 3 — Consume Context

Ab hum context ke data ko access karenge.

Iske 2 common ways hain:

### Method 1 — Using Context.Consumer

jsx <ColorContext.Consumer>     {(value) => (         <p style={{ color: value.color }}>             Color code: {value.color}         </p>     )} </ColorContext.Consumer> 

---

### Method 2 — Using useContext Hook

jsx import { useContext } from "react";  const { color } = useContext(ColorContext); 

Ye modern aur cleaner approach hai.

Mostly real-world applications me useContext hi use hota hai.

---

# Full Example

## Creating Context

jsx import { createContext } from "react";  export const ColorContext = createContext(); 

---

## Creating Provider

jsx import { useState } from "react";  function App() {     const [color, setColor] = useState("#000000");      return (         <ColorContext.Provider value={{ color, setColor }}>             <ChildComponent />         </ColorContext.Provider>     ); } 

---

## Consuming Context

jsx import { useContext } from "react"; import { ColorContext } from "./ColorContext";  function Box() {     const { color } = useContext(ColorContext);      return (         <div style={{ backgroundColor: color }}>             Current Color: {color}         </div>     ); } 

---

# Closest Provider Concept

Ek important cheez samajhna bahut zaruri hai.

Jab hum:

jsx useContext(ColorContext) 

call karte hain, React component tree me upward search karta hai aur nearest matching provider ko find karta hai.

Example:

jsx <ColorContext.Provider value="red">     <ComponentA>          <ColorContext.Provider value="blue">             <ComponentB />         </ColorContext.Provider>      </ComponentA> </ColorContext.Provider> 

Agar ComponentB context access karega:

jsx useContext(ColorContext) 

toh usse:

text blue 

milega because nearest provider wahi hai.

---

# Default Value

Aap context create karte waqt default value bhi de sakte ho.

jsx const ColorContext = createContext("black"); 

Agar React ko koi matching provider nahi milta toh ye default value use hoti hai.

---

# Creating Custom Provider

Real-world applications me usually hum custom provider component banate hain.

Example:

jsx import { createContext, useState } from "react";  export const ColorContext = createContext();  function CustomColorProvider({ children }) {     const [color, setColor] = useState("black");     const [background, setBackground] = useState("white");      const changeColor = (newColor, newBackground) => {         setColor(newColor);         setBackground(newBackground);     };      const backToDefault = () => {         setColor("black");         setBackground("white");     };      return (         <ColorContext.Provider             value={{                 color,                 background,                 changeColor,                 backToDefault             }}         >             {children}         </ColorContext.Provider>     ); }  export default CustomColorProvider; 

---

# Why Are We Using children?

children React ka special prop hai jo "wrapped components" ko represent karta hai.

Example:

jsx <CustomColorProvider>     <App /> </CustomColorProvider> 

Yahan:

jsx <App /> 

actually children prop ban jata hai.

Isliye provider component wrapped components ko render kar pata hai.

---

# What Is Happening Under The Hood?

Surface level par Context simple lagta hai but internally React kaafi interesting kaam karta hai.

Basic flow:

text Provider stores value ↓ React tracks subscribed consumers ↓ When provider value changes ↓ Consumers re-render 

Important point:

text Context API does NOT prevent re-renders. 

Agar provider ka value object change hota hai toh saare subscribed consumers re-render ho sakte hain.

Isi wajah se large applications me unnecessary re-renders performance issue create kar sakte hain.

---

# Problems Context API Introduces

Context API useful hai but perfect nahi hai.

## 1. Unnecessary Re-renders

Agar provider ki value frequently change ho rahi hai toh multiple components unnecessarily re-render ho sakte hain. matalab suppose humne ek aisa context crate kiya jisme 
ye teen states hain
``` js
const value = {
    user,
    profile,
    location
} 
``` 
Aur ye object hum provider ke value prop me pass kar rahe hain.
now suppose location state change hoti hai ,Ideally kya hona chahiye?

Sirf wahi components re-render hone chahiye jo location use kar rahe hain.

But actual me kya hota hai?

Wo components bhi re-render ho jate hain jo:

* sirf user use kar rahe the
* ya sirf profile use kar rahe the

Reason?

React shallow comparison karta hai.

Jab bhi provider ka value prop change hota hai, React old object aur new object compare karta hai.

Example:
```js
oldValue !== newValue
```
Even agar object ke andar sirf ek property change hui ho, fir bhi pura object naya create hota hai.

React ke perspective se:
```js
previousObject !== newObject
```
Isliye React assume karta hai ki context value change ho gayi hai aur saare subscribed consumers ko re-render kar deta hai.
# How To Reduce This Problem

## 1. Split Contexts

Ek bada context banane ki jagah:
- separate UserContext
- separate ProfileContext
- separate LocationContext

banana better hota hai.

Ye unnecessary re-renders reduce karta hai.

---

## 2. Use useMemo

Provider value ko memoize kar sakte hain.

jsx const value = useMemo(() => ({     user,     profile,     location }), [user, profile, location]); 

Isse unnecessary object recreation reduce hoti hai.

---

## 3. Use React.memo

Consumer components ko memoize karke bhi extra re-renders reduce kiye ja sakte hain.

---

# Common Beginner Mistake

Beginners usually:
- authentication
- theme
- profile
- cart
- notifications
- settings

sab kuch ek hi giant context me daal dete hain.

Initially ye simple lagta hai.

But large applications me:
- performance issues
- unnecessary re-renders
- maintainability problems

create hone lagte hain.

Isi wajah se production-level applications me contexts ko logically separate karna preferred approach hota hai.
---

## 2. Harder Debugging

Large applications me multiple nested providers debugging difficult bana dete hain.

---

## 3. Not Ideal For Complex State Logic

Complex async logic, middleware, caching etc. ke liye Context alone enough nahi hota.

Isi wajah se libraries like:
- Redux
- Zustand
- Recoil

exist karti hain.

---

# When Should I Avoid Context API?

Avoid Context API when:
- state bahut frequently update hoti ho
- application extremely large ho
- advanced state logic ho
- performance optimization important ho

Good use cases:
- Theme
- Authentication
- Language
- User preferences
- Dark mode

Bad use cases:
- Real-time dashboards
- Heavy global state updates
- Complex enterprise state management


---

# Most Important Intuition

The biggest misunderstanding is:

text Context API = Global State Management 

Actually:

text Context API ka primary goal prop drilling solve karna hai. 

Global state management sirf ek side effect jaisa use case hai.

---
# Real-Life Use Case of Context API

Ab tak humne Context API ka theoretical understanding dekha.

But ab ek real-world use case dekhte hain jo maine khud use kiya tha authentication flow me.

Suppose frontend se maine login request backend ko bheji.

Backend:
- user ko verify karta hai
- session create karta hai
- aur session cookie browser ko bhej deta hai

Ab expected behavior kya hona chahiye?

Agar user successfully login ho gaya hai, toh page refresh ke baad bhi user logged-in hi rehna chahiye.

But problem yahan start hoti hai.

Jaise hi hum page refresh karte hain:
- React components unmount ho jate hain
- fir dubara recreate hote hain
- aur saari React states reset ho jati hain

Toh frontend ke perspective se:

text id="d1dltv" user state reset ho gayi 

Aur UI logout state show karne lagta hai.

But actually user logout nahi hua hota.

Reason?

Browser me session cookie abhi bhi valid hoti hai.

Matlab backend ke paas abhi bhi valid session exist karta hai.

---

# How Context API Solves This

Is problem ko solve karne ke liye hum ek:

text id="0t64wo" AuthContext 

create karte hain.

Is context ke andar hum:
- logged-in user details
- authentication state
- login/logout functions

store karte hain.

---

# Restoring User State After Refresh

Ab AuthProvider ke andar ek useEffect lagaya ja sakta hai.

Ye component mount hote hi backend ko request bhejega:

text id="xvt8jy" checkIsLoggedIn() 

ya

text id="bm79gh" getMe() 

type endpoint par.

Ye endpoint simply currently logged-in user ki details return karta hai agar session valid ho.

Since refresh ke baad bhi session cookie valid hoti hai:
- backend user ko identify kar lega
- user details return kar dega

Fir hum:
- user data ko context state me store kar denge
- aur pura app us updated auth state ko access kar payega

---

# Why Wrapping The Entire App Matters

Usually hum:

jsx id="n8r02q" <AuthProvider>     <App /> </AuthProvider> 

is tarah pura app wrap karte hain.

Isse:
- navbar
- profile page
- protected routes
- dashboard

sab components same authentication state access kar pate hain.

Aur application me consistency bani rehti hai.

---

# Protected Routes

Is approach ka ek aur major advantage hai.

Protected routes easily implement kiye ja sakte hain.

Example:

jsx id="rsvsbl" if (!user) {     return <Navigate to="/login" />; } 

Agar context me user exist nahi karta:
- route block ho jayega
- user login page par redirect ho jayega

Otherwise protected page accessible rahega.

---

# Core Understanding

Important baat ye samajhna hai ki:

text id="9ej7wu" Context API authentication perform nahi karta. 

Authentication actually:
- backend
- sessions
- cookies
- tokens

handle karte hain.

Context API bas frontend me:
- authentication state
- user information
- consistency

maintain karne me help karta hai.

---

# Final Intuition

Ye ek bahut practical example hai ki Context API sirf theory nahi hai.

Real-world applications me hum ise use karte hain:
- authentication state manage karne ke liye
- app-wide consistency maintain karne ke liye
- protected routes handle karne ke liye
- refresh ke baad user session restore karne ke liye

Isi wajah se Context API small to medium authentication systems me kaafi commonly use hota hai.

---

# Summary

Context API React ka built-in mechanism hai jo deeply nested components ko directly shared data access karne deta hai without prop drilling.

Ye:
- cleaner code likhne me help karta hai
- deeply nested data sharing simplify karta hai
- small to medium applications ke liye kaafi useful hai

But:
- excessive usage performance issues create kar sakta hai
- complex applications me dedicated state management libraries better option ho sakti hain


