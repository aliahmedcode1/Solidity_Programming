# Solidity Programming

Ali Ahmed ke notes — jo kuch main ne Solidity Programming me parha hai, apne lafzon me. Saari misalein mere apne chhote se Hello contract se hain jo main ne Remix me banaya tha.

## Pehla Contract
Mera pehla contract bas itna tha: `string public hello = "Hello bhai";` Jo cheez `public` likhi ho, Remix me us ka button khud ban jata hai aur dabane par value aa jati hai. Jo function sirf value badle us par gas lagti hai, jo sirf parhe us par gas nahi lagti.

## Storage, Memory aur Calldata
Storage almari hai, jo cheez wahan rakhi wo hamesha rehti hai aur baad me badli bhi ja sakti hai. Memory mez hai, function chalne tak rehti hai, function khatam to mez saaf. Calldata wo kagaz hai jo bahar se aya hai, usay parh sakte hain lekin badal nahi sakte. Jo value baad me chahiye ho aur badalni bhi ho, wo storage me rakhtay hain.

## View, Pure aur Event
`view` wala function sirf storage parhta hai, badalta nahi. `pure` wala na parhta hai na badalta hai, sirf hisaab kar ke jawab deta hai. Event elaan hai, jab contract me kuch ho to `emit` kar ke duniya ko bata diya jata hai, jaise kis ne hello badla.

## Data Types aur msg
`uint256` number ke liye, `address` wallet ke pate ke liye, `bool` haan ya na ke liye, aur `string` lafzon ke liye hota hai. `msg.sender` batata hai function kis ne bulaya, aur `msg.value` batata hai kitna ETH bheja gaya.

## Mapping
Mapping register hai, filter nahi. Ek address do, us ke saamne likhi ek value milti hai, jaise contacts me naam search karo to sirf usi ka number khulta hai, poori list nahi aa jati. `balance[saraAddress]` ka jawab sirf Sara ki value hai, saare address nahi.

## Visibility, Payable aur Require
`public` ko koi bhi bula sakta hai, `external` ko sirf bahar se, `internal` ko contract ke andar se aur beta contract bhi, aur `private` ko sirf wahi contract. Yaad rakhne ka tareeqa: private sirf main, internal main aur mera beta. `payable` likha ho to function ETH le sakta hai, na likha ho aur ETH bhejo to transaction fail. `require` pehredaar hai, shart poori na ho to poori transaction wapas yani revert ho jati hai, lekin gas phir bhi lagti hai.

## Constructor aur Modifier
Constructor contract bante waqt sirf ek baar chalta hai, us ke baad kabhi nahi, aur shuruaati value set karta hai jaise owner. Modifier function se pehle check lagata hai, jaise `onlyOwner` pehredaar hai ke sirf owner hi aage ja sakta hai. Modifier me `_;` ka matlab hai check pass ho gaya, ab asal function chalao.

## Struct aur Array
Struct identity card hai, ek bande ki saari maloomat ek jagah, jaise mere Hello contract me Visitor ka card jis me naam aur message hai. Array un cardon ki file hai, ek ke baad ek list. `push` se naya card file ke aakhir me lag jata hai. Card kholne ke liye number dalna padta hai, pehla card 0 number par hota hai, address nahi dalna. Maine apna pehla Solidity error khud solve kiya tha, `Visitor` bare V wala card ka design hai aur `visitors` chhote v wali file hai, naam ulta likha to error aya tha.

## Inheritance
Inheritance matlab child contract apne parent contract se cheezein aur function le leta hai, dobara likhna nahi padta. Mere `HelloChild is Hello` me beta ko hello, visitors aur signGuestbook sab mil gaye, aur beta ne apna naya function bhi bana liya.

## Interface
Interface menu card hai. Us par sirf function ke naam likhe hote hain, andar ka kaam nahi likha hota. Is se doosre contract ko us ka poora code liye baghair, sirf address de kar bulaya ja sakta hai. Menu par biryani likhi hoti hai, biryani kitchen me banti hai, interface menu hai aur doosra contract kitchen.

## Custom Error
Custom error is liye use karte hain ke gas kam lage aur paisay kam lagein. Require me lambi line likhne se zyada jagah aur zyada gas lagti hai, custom error sirf chhota sa naam hai jaise `EmptyMessage`. Kaam dono ka ek hi hai, galat kaam rok kar transaction wapas karna, farq sirf kharcha hai.

## Receive aur Fallback
`receive` tab chalta hai jab koi contract me seedha ETH bheje aur koi function call na kare. Is ke saath `payable` lazmi hai warna ETH wapas chala jayega. `fallback` tab chalta hai jab koi aisa function call kar de jo contract me hai hi nahi, ya ETH data ke saath bheja jaye.

## Library
Library me wo cheezein save kar lete hain jo baar baar use hoti hain, is me bohat si cheezein rakh sakte hain jaise hisaab kitab wale function. Phir jo contract chahe wahan se utha kar use kar le, dobara wahi code nahi likhna padta. Fund Me wala PriceConverter bhi library hi hai.

## Enum
Enum chuninda options ki list hai, jab kisi cheez ki sirf chand hi halatein ho sakti hain. Mere Hello contract me Mood sirf Happy, Sad ya Angry ho sakta hai. Andar se ye number hain, Happy 0, Sad 1, Angry 2, kyun ke coding me counting 0 se shuru hoti hai. Fix Karachi app ke status Pending, In Progress aur Resolved bhi enum hi hain.

## Loop
Loop ek kaam baar baar karwata hai baghair baar baar likhe. Ye JavaScript wale for loop jaisa hi hai, bas Solidity me `i` ke saath type likhna padta hai, `uint256 i = 0`. Fund Me ke withdraw me loop saare funders ki list par chal kar har ek ka record saaf karta hai.

## Constant aur Immutable
Constant ki value code likhte waqt tay hoti hai, jaise `MINIMUM_USD = 5e18`. Immutable ki value constructor me deployment par set hoti hai, jaise owner ka address. Us ke baad dono badalti nahi, aur dono par gas bhi kam lagti hai.

