

 ## nowe pola

        <input type="date">
        <input type="datetime">
        <input type="datetime-local">
        <input type="month">
        <input type="week">
        <input type="time">

        <input type="number">
        <input type="range">

        <input type="email">
        <input type="tel">

        <input type="url">

        <input type="color">

        <input type="search">



## nowe atrybuty

        autocomplete
        autofocus
        min/max
        step
        list
        placeholder
        required
        pattern
        formnovalidate

- nowe elementy formularzy

        <progress>
        <output>
        <datalist>


## walidacja formularzy

- input

        required
        pattern="[0-9]{2}-[0-9]{3}"
        formnovalidate

- form

        novalidate

- metody Constraint Validation API

        element.willValidate // true,false
        element.validationaMessage - zwraca komunikat
        element.checkValidity() // true,false
        element.setCustomValidity()

        element.validity.valid  - właściwość, nic więcej nie wywołuje
        element.validity.valueMissing
        element.validity.typeMismatch
        element.validity.aptternMismatch
        element.validity.tooLong