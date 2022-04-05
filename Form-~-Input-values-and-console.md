### Adding a Form ~ take Input values and console.log

1. First add event listeners to your input elements like onChange, onBlur etc.
<input type="text" onChange={titleChangeHandler}/>
2. Write a function titleChangeHandler to get input values

`constant titleChangeHandler = (event) => {`
   `console.log(event.target.value)`
`};`

3. Then we save the value in useState and send that value on form submit
