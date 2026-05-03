# puzzle 1

<script>
const text = "ssmmkeeww";
const myArray = text.split("");

const chars = [];

for(let i = 0; i < text.length(); i++)
{
	for(const item of myArray){
        if(!chars.includes(myArray[i])){
           chars.push(myArray[i]);
        }
    }
}



alert(chars.join(", "));
</script>
