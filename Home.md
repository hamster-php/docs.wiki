Welcome to the test wiki!Афинный шифр относится к шифру подстановки.
Принцип: каждой букве алфавита размера m 
ставится в соответствие число из диапазона 0… m-1 затем
вычисляется новое число по формуле для шифрования:

E(x)=(ax+b)mod m

Математическая формула для расшифровки

D(x)=1/a(x-b)mod m, где

х - номер шифруемой буквы в алфавите,
m - размер алфавита,
a, b - ключ шифра, 
a , m - взаимно простые числа т.е. не имеют общих делителей кроме 1

Создаем массив алфавита (диапазон элементов)
$alf = range('A','Z');

Выбираем число (а) 1, 3, 5, 7, 9, 11, 15, 17, 19, 21, 23 , 25 
взаимно простое  с числом (m) 26 допустим - 3. Число b в интервале от 
1 до 26 допустим  - 4.
$a = 3;
$b = 4;

Преобразуем зашифрованное слово в массив
$arr = str_split($txt); 

Перебираем массив и соотносим ключ текущего элемента 
с переменной $key на каждой итерации.
foreach ($arr as $key => $val)

Поиск данного значения в массиве и возвращает 
ключ первого найденного элемента в случае удачи
$key = array_search ($val, $alf);

Формула модульной математики
$e = $alf[($a*$key+$b)%26];

a взаимно обратное к x по модулю m  вычисляется
по формуле ax(mod m)=1, тогда x=a(mod m)

$x=$a*$a%26;

Формула для дешифратора
$d = $alf[($x*($key1-$b))%26];

первый вариант кода
<?
$alf = range('A','Z'); 
$a = 3;
$b = 4;
$txt = 'HOM';
$txt1 = 'ZUO';

$arr = str_split($txt);
$arr1 = str_split($txt1);
 
 foreach ($arr as $key => $val)
 {
	 $key  = array_search ($val, $alf);
	 $e = $alf[($a*$key+$b)%26];
	 echo "$val => $e", "<br>";
 }


foreach ($arr1 as $key1 => $val1)
 {
	 $key1  = array_search ($val1, $alf);
	
         $x=$a*$a%26;

         $d = $alf[($x*($key1-$b))%26];

	 echo "$val1 => $d", "<br>";
 }

второй вариант кода

<?
$alf = range('A','Z'); 
$a = 3;
$b = 4;
$txt = 'HOM';
echo "$txt", "<br>";
 function kod_Affine($txt){
	global $alf, $a, $b;
	$result = '';
	$arr = str_split($txt); 
		foreach ($arr as $key => $val){ 
		$key = array_search ($val, $alf);
                $e = $alf[($a*$key+$b)%26];
	        $result .= $e; 
	}
	return $result;
}
echo kod_Affine($txt);
echo  "<br>";

$txt1 = 'ZUO';
echo "$txt1", "<br>";

function dekod_Affine($txt1){
	global $alf, $a, $b;
	$result1 = '';
	$arr1 = str_split($txt1); 
		foreach ($arr1 as $key1 => $val1){ 
		$key1 = array_search ($val1, $alf);
                $x=$a*$a%26;
                $d = $alf[($x*($key1-$b))%26];
                $result1 .= $d; 
	}
	return $result1;
}
echo dekod_Affine($txt1);


