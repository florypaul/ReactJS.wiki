### Adding a Form ~ take Input values and console.log

1. First add event listeners to your input elements like onChange, onBlur etc.
<input type="text" onChange={titleChangeHandler}/>
2. Write a function titleChangeHandler to get input values

`constant titleChangeHandler = (event) => {`
   `console.log(event.target.value)`
`};`

3. Then we save the value in useState and send that value on form submit
`const [enteredTitle, setEnteredTitle] = useState('');`
`const [enteredAmount, setEnteredAmount] = useState('');`
`const [enteredDate, setEnteredDate] = useState('');`


`const titleChangeHandler = (event) =>{`
    `setEnteredTitle(event.target.value);`
    `console.log(enteredTitle)`
`}`

`const amountChangeHandler = (event) =>{`
    `setEnteredAmount(event.target.value);`
    `console.log(enteredAmount)`
`}`

`const dateChangeHandler = (event) =>{`
    `setEnteredDate(event.target.value);`
    `console.log(enteredDate)`
`}`