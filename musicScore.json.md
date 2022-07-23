abc,xyz
"^A,",㣩
"_B,",㣩
"B,",𢓡
"^B,",㣮
"_C,",𢓡
"C,",㣮
"^C,",㣳
"_D,",㣳
"D,",㣹
"^D,",黃
"_E,",黃
"E,",大
"^E,",太
"_F,",大
"F,",太
"^F,",夾
"_G,",夾
"G,",姑
"^G,",仲
_A,仲
A,㽔
^A,林
_B,林
B,夷
^B,南
_C,夷
C,南
^C,無
_D,無
D,應
^D,潢
_E,潢
E,汏
^E,汰
_F,汏
F,汰
^F,浹
_G,浹
G,㴌
^G,㳞
_a,㳞
a,㽔
^a,淋
_b,淋
b,洟
^b,湳
_c,洟
c,湳
^c,潕
_d,潕
d,㶐
^d,㶂

var abcToxyz = [['^A,', '㣩'], ['_B,', '㣩'], ['B,', '𢓡'], ['^B,', '㣮'], ['_C,', '𢓡'], ['C,', '㣮'], ['^C,', '㣳'], ['_D,', '㣳'], ['D,', '㣹'], ['^D,', '黃'], ['_E,', '黃'], ['E,', '大'], ['^E,', '太'], ['_F,', '大'], ['F,', '太'], ['^F,', '夾'], ['_G,', '夾'], ['G,', '姑'], ['^G,', '仲'], ['_A', '仲'], ['A', '㽔'], ['^A', '林'], ['_B', '林'], ['B', '夷'], ['^B', '南'], ['_C', '夷'], ['C', '南'], ['^C', '無'], ['_D', '無'], ['D', '應'], ['^D', '潢'], ['_E', '潢'], ['E', '汏'], ['^E', '汰'], ['_F', '汏'], ['F', '汰'], ['^F', '浹'], ['_G', '浹'], ['G', '㴌'], ['^G', '㳞'], ['_a', '㳞'], ['a', '㽔'], ['^a', '淋'], ['_b', '淋'], ['b', '洟'], ['^b', '湳'], ['_c', '洟'], ['c', '湳'], ['^c', '潕'], ['_d', '潕'], ['d', '㶐'], ['^d', '㶂']]


const map = new Map( abcToxyz)
console.log('Map Iteration 1')
for (let [k, v] of map) {
    console.log(k, v)
}
console.log('Map Iteration 2')
for (let k of map.keys()) {
    console.log(k, map.get(k))
}
console.log('Map Iteration 3')
for (let v of map.values()) {
    console.log(v)
}
console.log('Map Iteration 4')
for (let [k, v] of map.entries()) {
    console.log(k, v)
}
console.log('Map Iteration 5')
map.forEach(function(v, k) {
    console.log(k, v)
})