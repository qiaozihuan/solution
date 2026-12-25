## 前言

比较 nortan 的模拟题。考场上 A 了。

蒟蒻的第一篇题解 qaq。

## 题意

他给了四种基本类型，通过基本类型定义结构体，通过类型定义变量。你要模拟出变量占用的位置。

CCF 给的解释还是很 ~~sb~~ 的。

解释一下：对于每一个**类型**，有 $3$ 个**基本参数**：名称、对齐要求、大小。

对于结构体类型，还有非基本的参数，也就是他们里头的元素的名称、对齐要求、大小等。

对于每一个**元素**，有 $3$ 个参数：名称、类型、首地址。

关于这个对齐要求：看灵魂画手画的图

![](https://cdn.luogu.com.cn/upload/image_hosting/5cduc1ye.png)

其中红色是 `byte` 类型，绿色是 `int` 类型。

对于第一行，先定义了一个 `byte` 再定义一个 `int`，由于对齐要求限制，`int` 类型元素的头地址是从 $4$ 开始，而非 `byte` 元素后面的 $1$。结构体的大小为 $8$。

对于第二行，先定义了一个 `int` 再定义一个 `byte`，`byte` 类型的元素已经对齐。但因为整个结构体的大小也应整除对齐要求，所以该结构体的长度也是 $8$，而不是 `byte` 元素后面的那一位 $5$。

## 开题

### 类型与变量的处理

```cpp
using hash_t=unsigned int;

struct Type{
	int n;//子元素个数
	int type[maxn];//子元素类型编号
	std::unordered_map<hash_t,int> name;//子元素名称与类型的映射
	char names[maxn][12];//子元素名称
	ll Size;//类型大小
	ll Req;//类型对齐要求
	ll Pos[maxn];//相对位置（重要）
}type[maxn];
```

有没有发现上述代码遗漏了类型名称。我使用 hash 处理。

```cpp
std::unordered_map<hash_t,int> typeName;
```

但是完全没必要多套一层 hash，可以直接以 `std::string` 为键。

这里我认为有必要使用指针。指针可以缩短代码长度，比如接下来你将会看到的 `type[type[typid].type[eleid]].Size`，使用指针的话就会变成 `typ->type[eleid]->size`。

对于每一个**变量**，也需要结构体和 hash 处理。

```cpp
std::unordered_map<hash_t,int> elemName;

struct Element{
	int type;
	ll Addr;//绝对位置，注意！
	char name[12];
}elem[maxn]; 
```

### 初始化基本类型

对于基本类型，需要在一开始就给他参数初始化。

```cpp
void init(){
	type[1].n=type[2].n=type[3].n=type[4].n=0;
	typeName.emplace(toHash((char*)"byte"), 1);
	typeName.emplace(toHash((char*)"short"),2);
	typeName.emplace(toHash((char*)"int"),  3);
	typeName.emplace(toHash((char*)"long"), 4);
	type[1].Size=type[1].Req=1ll;
	type[2].Size=type[2].Req=2ll;
	type[3].Size=type[3].Req=4ll;
	type[4].Size=type[4].Req=8ll;
	tcnt=4;//类型总个数
}
```

这里面其实有很多地方写的比较复杂，比如 `emplace` 可以用 `[]=` 代替。

## 可爱的操作们

### 操作 1：定义类型

这些操作的代码又臭又长。代码见[完整代码](https://www.luogu.com.cn/paste/te9knosv)。

在定义类型的时候，我们需要处理的是各个元素的**相对位置**，以及整个类型的基本参数。

注意一点：`struct Type` 中的每一个元素在这里都应该被赋值！一个一个地检查、赋值！

### 操作 2：定义元素

与上面同理。每一个元素都要被赋值！

当然注意你的 hash 表添加元素了吗？

### 操作 3：访问元素

注意，查询操作都分两段完成：

- 查询变量
- 查询变量内的元素（很像剪枝 dfs/bfs）

访问元素类似于搜索。但是可以不用递归。

我的操作方式是先将输入读完，在一步一步地处理每个元素的 hash 值。

这里要注意的是，每次更新答案的时候应使答案**加上**元素的相对位置。

```cpp
eleid=type[typid].name.find(getNext(st,count))->second;
ans+=type[typid].Pos[eleid];
typid=type[typid].type[eleid];
```

这是核心代码。首先先找到当前元素的 id，更新答案，最后“进入下一层”，也就是找到当前元素的类型id。

同时注意点到为止。保证每次答案都是当前“层数”访问元素的头地址，就可以做到随时停止。

### 操作 4：访问地址

同理。把上面的答案反着来访问，每次更新地址的时候**减去**元素的相对位置。

同时可以剪枝。如果访问到当前“层”的空隙，直接 `return`。（可以避免访问到神秘元素）。

判断当前层 `Addr` 处有元素（可能下一层就没有元素了）：

`type[typid].Pos[eleid] <= Addr and Addr < type[typid].Pos[eleid] + type[type[typid].type[eleid]].Size`

```cpp
Addr-=type[typid].Pos[eleid];
strcat(s,type[typid].names[eleid]);
strcat(s,".");
typid=type[typid].type[eleid];
flag=true;
break;
```

注意：这一段代码是在遍历当前层包含的元素时写的。

最外层套上 `while(type[typid].n)` 即可让你的程序访问到基本类型，因为基本类型的 $n=0$。

## 完整代码

[有 200 行，放云剪贴板里咯。](https://www.luogu.com.cn/paste/te9knosv)
