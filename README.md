# Simple-temperature-converter1-level-1-task-3-OIBSIP
<!DOCTYPE html>
<html>
<head>
    <title>Temperature Converter
     beginnerlevel</title>

<style>

body{
    background:white;
    font-family:Arial;
    justify-content:center;
    align-items:center;
    
}
h1{
    color:pink;
}
.box{
    background:black;
    padding:30px;
    width:320px;
    text-align:center;
    
}

p{
  color: red;
}

input{
    padding:10px;
    margin:10px;
    border:none;
    color:black;
    font-size:16px;
}
select{
    padding:10px;
    margin:10px;
    border:none;
    color:black;
    font-size:16px;
}

button{
    background:blue;
    color:lightgreen;
    border: :0px;
    
}

#result{
    color:green;
}

</style>
</head>

<body>

<div class="box">

    <h1>  Smart Temperature Converter </h1>

    <input type="number"
    id="temp"
    placeholder="Enter Temperature value">
    <p>options</p>

    <select id="unit1">
              <option value="fc">
            Fahrenheit to Cel
        </option>
        
     </select>
     <select id="unit2">
        <option value="cf">
            Cel to Fahrenheit
        </option>
      </select>

    <br>

    <button onclick="convertTemp()">
        Submit or convert
    </button>
    
    <div id="result"> value=</div>

</div>

<script>

function convertTemp(){

    let temp =
    document.getElementById("temp").value;

    let unit1 =
    document.getElementById("unit1").value;
    let unit2 =
    document.getElementById("unit2").value;
  

    let result;

    if(unit2=="cf"){

        result = (temp * 9/5) + 32;

        document.getElementById("result")
        .innerHTML =
        temp + "°C = " +
        result.toFixed(2) + "°F";
    }

    else{

        result = (temp - 32) * 5/9;

        document.getElementById("result")
        .innerHTML =
        temp + "°F = " +
        result.toFixed(2) + "°C";
    }

}

</script>

</body>
</html>
