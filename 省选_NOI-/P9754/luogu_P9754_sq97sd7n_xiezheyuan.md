## 前言

大模拟……无耻大模拟毁我青春（指 T2 没写）[详情](https://www.luogu.com.cn/blog/xiezheyuan/csp-s-2023-you-ji)

讲一下我赛时的思路吧。本题解的思路可能会比较特立独行，大家就凑着看看吧。

由于是赛时代码，所以有许多冗余内容。大家不要 diss 就行。

## 思路

### 声明

对于一个变量、或是结构体，需要保存它们的一些基本信息。比如说名称、类型、对齐要求、大小以及成员信息（若有）。

注意对于结构体而言，里面的分区是独立的。为什么呢？引出一个引理：

> 引理 1：对于一个结构体，其中成员的起始内存地址的相对关系永不改变。也就是说，对于每一个结构体变量，两两内部成员起始内存地址的差不变。

证明：由于对齐要求为成员对其要求的最大值，因此我们每声明一个结构体，都可以令起始地址为 $0$ 建立每一个成员的起始内存地址信息。而结构体的起始内存地址需要对齐，也就是说，每个位置都满足成员的对齐要求（因为 $1,2,4,8$ 两两之间的最小公倍数等于其中的最大值）。

说句闲话：如果题目中说对其要求为成员的最小值，则难度增加了许多倍，至少我不会复杂度正确的算法。

然后我们可以在声明中加入各个成员起始内存地址信息。具体我们来看一下代码实现：

首先是成员变量信息的结构体：

```cpp
struct son{
	string name;
	int def,pos;
	son(int d,int p,string n){
		name = n;
		def = d;
		pos = p;
	}
	bool operator<(son x) const {
		return pos < x.pos;
	}
};
```

其中 `name` 为名称，`def` 为成员定义的编号（注意定义与成员变量本身不同），`pos` 为起始内存相对地址。

然后便是定义的结构体了：

```cpp
struct node{
	string name;
	int type;
	int dq;
	int siz;
	vector<son> sons;
	map<string,int> np;
} a[N];
int tot;
```

`name` 表示定义的东西的名称。`type` 表示定义的类型（从 $0\sim5$ 为 `byte`、`short`、`int`、`long` 和自定义结构体）。

`dq` 表示对齐要求，`siz` 表示占用空间大小（注意这与对其要求不同）。`sons` 表示成员，`np` 是为了快速寻找指定成员名称对应成员编号的映射。

为了省事，我直接将基本类型变量也变成定义了。（好吧其实并不省事）

据此，我们就可以写出四个构建变量定义的函数：

```cpp
node mkbyte(string name){
	node nd;
	nd.name = name;
	nd.type = 0;
	nd.dq = nd.siz = 1;
	return nd;
}

node mkshort(string name){
	node nd;
	nd.name = name;
	nd.type = 1;
	nd.dq = nd.siz = 2;
	return nd;
}

node mkint(string name){
	node nd;
	nd.name = name;
	nd.type = 2;
	nd.dq = nd.siz = 4;
	return nd;
}

node mklong(string name){
	node nd;
	nd.name = name;
	nd.type = 3;
	nd.dq = nd.siz = 8;
	return nd;
}
```

当然你还需要定义一个定义名称与定义编号的映射备用。

```cpp
map<string,int> namelst;
```

### 变量

由于我们将基本类型变量用定义来表达，所以变量我们只需要保存：

- 变量在内存的首地址 `fir`。
- 定义的编号 `def`。

```cpp
struct var{
	int fir;// first memory address
	int def;// defintion in nodes
	var(int x = 0,int y = 0){
		fir=x,def=y;
	}
	bool operator<(var x) const {
		return fir < x.fir;
	}
} v[N];
int lst,vtt;
```

其中 `lst` 是供后文中新建变量时保存的当前最后一个变量的尾地址。

同时我们需要名称与变量编号的映射、变量编号与名称的映射。

```cpp
map<string,int> namevar;
map<int,string> varname;
```

### 操作 1


按照之前的思路钦定从 $0$ 地址开始考虑对齐问题。然后枚举每一个变量一一考虑对齐问题即可。最后记得处理一个尾部对齐问题。直接放代码吧，没什么好说的：

```cpp
if(op == 1) {
	string s;
	int k;
	cin>>s>>k;
	int lst = 0;
	node stru;
	stru.name = s;
	stru.type = 4;
	stru.dq = stru.siz = 0;
	for(int i=1; i<=k; i++) {
		string t,n;
		cin>>t>>n;
		if(t == "byte") {
			a[++tot] = mkbyte(n);
			stru.sons.push_back(son(tot, lst, n));
			stru.np[n] = stru.sons.size() - 1;
			lst = (lst + 1);
			stru.dq = max(stru.dq, 1ll);
		} else if(t == "short") {
			a[++tot] = mkshort(n);
			if(lst % 2) lst = (lst + (2 - (lst % 2)));
			stru.sons.push_back(son(tot, lst, n));
			stru.np[n] = stru.sons.size() - 1;
			lst = (lst + 2);
			stru.dq = max(stru.dq, 2ll);
		} else if(t == "int") {
			a[++tot] = mkint(n);
			if(lst % 4) lst = (lst + (4 - (lst % 4)));
			stru.sons.push_back(son(tot, lst, n));
			stru.np[n] = stru.sons.size() - 1;
			lst = (lst + 4);
			stru.dq = max(stru.dq, 4ll);
		} else if(t == "long") {
			a[++tot] = mklong(n);
			if(lst % 8) lst = (lst + (8 - (lst % 8)));
			stru.sons.push_back(son(tot, lst, n));
			stru.np[n] = stru.sons.size() - 1;
			lst = (lst + 8);
			stru.dq = max(stru.dq, 8ll);
		} else {
			int pos = namevar[t];
			if(lst % a[pos].dq) lst = (lst + (a[pos].dq - (lst % a[pos].dq)));
			stru.sons.push_back(son(pos, lst, n));
			stru.np[n] = stru.sons.size() - 1;
			lst = (lst + a[pos].siz);
			stru.dq = max(stru.dq, a[pos].dq);
		}
	}
	if(lst % stru.dq) lst = (lst + (stru.dq - (lst % stru.dq)));
	stru.siz = lst;
	cout<<stru.siz<<' '<<stru.dq<<'\n';
	a[++tot] = stru;
	namevar[s] = tot;
}
```

### 操作 2

同样的，借助全局变量 `lst`，我们可以快速新建变量，只需要新建 `var` 结构体即可。注意基本类型变量需要新建定义。

```cpp
if(op == 2) {
	string t,n;
	cin>>t>>n;
	if(t == "byte") {
		a[++tot] = mkbyte(n);
		v[++vtt] = var(lst, tot);
		cout<<lst<<'\n';
		lst = (lst + a[tot].dq);
		namelst[n] = vtt;
	} else if(t == "short") {
		a[++tot] = mkshort(n);
		if(lst % 2) lst = (lst + (2 - (lst % 2)));
		cout<<lst<<'\n';
		v[++vtt] = var(lst, tot);
		lst = (lst + a[tot].dq);
		namelst[n] = vtt;
	} else if(t == "int") {
		a[++tot] = mkint(n);
		if(lst % 4) lst = (lst + (4 - (lst % 4)));
		cout<<lst<<'\n';
		v[++vtt] = var(lst, tot);
		lst = (lst + a[tot].dq);
		namelst[n] = vtt;
	} else if(t == "long") {
		a[++tot] = mklong(n);
		if(lst % 8) lst = (lst + (8 - (lst % 8)));
		cout<<lst<<'\n';
		v[++vtt] = var(lst, tot);
		lst = (lst + a[tot].dq);
		namelst[n] = vtt;
	} else {
		int pos = namevar[t];
//				cout<<t<<' '<<a[pos].name<<' '<<a[pos].dq<<' '<<lst<<'\n';
		if(lst % a[pos].dq) lst = (lst + (a[pos].dq - (lst % a[pos].dq)));
		cout<<lst<<'\n';
		v[++vtt] = var(lst, pos);
		lst = (lst + a[pos].siz);
		namelst[n] = vtt;
	}
	varname[vtt] = n;
}
```

### 操作 3

这时可以将结构体的成员关系看成一个多叉森林，而这一个操作就是根据顺序找到一个点。

不过在完成这个操作之前，我们需要写一个将字符串按照 `.` 分割的函数 `split`：

```cpp
vector<string> split(string str,int l,int r){
	vector<string> vct;
	string buf;
	for(int i=l;i<=r;i++){
		if(str[i] == '.'){
			vct.push_back(buf);
			vector<string> vct2 = split(str, i + 1, r);
			for(string i : vct2){
				vct.push_back(i);
			}
			break;
		}
		buf += str[i];
	}
	if(vct.size() == 0) vct.push_back(buf);
	return vct;
}
```

然后就可以记录一个当前跳到的节点编号和起始内存地址（真实的）。一个一个跳即可。注意我们将变量和结构体成员分开了，所以我们需要先找变量再找结构体成员。

```cpp
if(op == 3) {
	string str;
	cin>>str;
	vector<string> strs = split(str, 0, str.size() - 1);
	int cur = 0;
	if(strs.size() == 1) {
		cout<<(v[namelst[strs[0]]].fir)<<'\n';
		continue;
	}
	cur = v[namelst[strs[0]]].def;
	int sp = v[namelst[strs[0]]].fir;
	strs.erase(strs.begin());
	for(string x : strs) {
		son cj = a[cur].sons[a[cur].np[x]];
		cur = cj.def;
		sp = sp + cj.pos;
	}
	cout<<sp<<'\n';
}
```

### 操作4

对于操作 4，我们在变量或者是某一个结构体的成员中暴力跑一个类似 `lower_bound` 的东西（其实也可以二分，而且非常方便，自然有序，但是我懒）。

然后你就找到了每一层的结构体。之后的操作就和操作 3 非常相似，一个一个往下跳即可。

```cpp
if(op == 4) {
	int need;
	cin>>need;
	int vp = 0;
	for(int i=1; i<=vtt; i++) {
		if(need <= (v[i].fir + a[v[i].def].siz - 1) && need >= v[i].fir) {
			vp = i;
			break;
		}
	}
	if(vp == 0) {
		cout<<"ERR\n";
		continue;
	}
	string str;
	int cur = v[vp].def;
	int sp = v[vp].fir;
	str += varname[vp];
	while(1) {
		if(a[cur].sons.size() == 0) {
			cout<<str<<'\n';
			break;
		}
		bool flag = 0;
		for(son i : a[cur].sons) {
//					cout<<(need-sp)<<' '<<(i.pos + a[i.def].siz - 1)<<' '<<(i.pos)<<'\n';
			if((need-sp) <= (i.pos + a[i.def].siz - 1) && (need-sp) >= (i.pos)) {
				flag = 1;
				cur = i.def;
				sp = sp + i.pos;
				str = str + '.' + i.name;
				break;
			}
		}
//				cout<<(need - sp)<<' '<<vp<<'\n';
		if(!flag) {
			cout<<"ERR\n";
			break;
		}
	}
}
```

## 总结

这一道题目考察了一定的代码能力，还普及了基本知识（对齐）。是一道不错的题目。

如果大家要完整代码的话可以私信我。
