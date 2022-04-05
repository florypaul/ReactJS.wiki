### Adding a Form ~ take Input values and console.log

1. First add event listeners to your input elements like onChange, onBlur etc.
<input type="text" onChange={titleChangeHandler}/>
2. write a function titleChangeHandler
constant titleChangeHandler = (event) => {
   console.log(event.target.value)
};
