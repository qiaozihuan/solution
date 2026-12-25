验题人题解。

Sub1 纯暴力即可，不过多讲述。
### Subtask #2
发现对区间每个数进行题目的自定义运算相当于对区间每个数的每个二进制位进行位运算操作。  
所以直接把每个数拆成 $63$ 位，每一位开一颗线段树维护区间位运算操作即可。  
时间复杂度：$O(q\log n\log V)$。
### Subtask #3
考虑如何才能不拆位地统计答案。  
发现答案是由一些位的与和、或和、异或和拼起来的，所以可以对每种自定义操作开三个数表示对应的答案是由哪些位用哪种运算拼起来的。因此线段树维护区间与、或、异或和，单点修改时用那三个数先与一下，再进行操作，然后再拼回来即可。  
时间复杂度：$O(q\log n)$。  
~~虽然，但是场上似乎有人直接用双 log 冲过了。~~
### Subtask #4
考虑如何在只有一种操作的情况下进行区间修改。  
实际上是非常简单的，可以直接开三颗线段树分别维护每种操作的各个位，答案还是直接把三个结果都拼起来就行了。  
另外一种差不多的写法是，只开一颗线段树，同样维护区间与、或、异或和，但是在区间修改和下传懒标记时先与上每种运算对应的那些位，再进行操作。  
时间复杂度：$O(q\log n)$。
### Subtask #5
考虑如何维护区间与、或、异或操作的同时还能区间查询区间与、或、异或和。  
设计懒标记 `la,lo,lx` 表示该区间的答案 `a,o,x` 需要先与 `la` 操作，再与 `lo` 操作，最后与 `lx` 操作后才能得到正确答案。分类讨论该如何下传懒标记（注：下文 `op->v` 的意义为如何用懒标记 `op` 更改变量 `v`，`/` 表示或者）。

1. `s[k].la->s[son].a/o/x`。直接 `s[son].a/o/x&=s[k].la` 即可。

2. `s[k].la->s[son].la/lo/lx`。同上。

3. `s[k].lo->s[son].a/o`。差不多地 `s[son].a/o|=s[k].lo` 就行。

4. `s[k].lo->s[son].x`。需要先判断一下该区间数字数量的奇偶，如果是奇数，则可以直接或，不然由于异或的性质，对应的二进制位将会被抵消完。

5. `s[k].lo->s[son].la/lo`。一样地直接或。

6. `s[k].lo->s[son].lx`。强制清空对应的二进制位，因为位于后面的 `lx` 不能影响或操作的懒标记。

7. `s[k].lx->s[son].a`。新的区间与和是由原区间与和（即区间都有 $1$ 的位）跟 $0$ 异或的部分拼上反的或和（即区间都有 $0$ 的位）跟 $1$ 异或的部分得到的。

8. `s[k].lx->s[son].o`。类似的，新的区间或和是由原区间或和（即区间至少有一个 $1$ 的位）跟 $0$ 异或的部分拼上反的与和（即区间至少有一个 $0$ 的位）跟 $1$ 异或的部分得到的。

9. `s[k].lx->s[son].x`。同样判断一下区间长度的奇偶，是奇数异或一下，不然就不管，因为抵消完了。

10. `s[k].lx->s[son].lx`。直接异或。

差不多就这几种情况，多数都易于编写。  
（为什么没有 `lx->la/lo` 呢？因为后面的懒标记操作不会影响前面。）

时间复杂度：$O(q\log n)$。
### Subtask #6
其实在完成了刚才的分讨之后就没啥难度了，结合一下 Sub4 和 Sub5，在区间改或者下传懒标记是记得先与一下对应操作的范围，最后再拼回去就行了。

完整时间复杂度：$O(n+m\log V+q\log n)$，~~常熟不小~~。

## 代码
```cpp
#include<bits/stdc++.h>
#define ull unsigned long long
#define mid ((l+r)>>1)
#define ls k<<1
#define rs k<<1|1
using namespace std;
const int N=5e5+1;
const ull V=LLONG_MAX;
struct node{
	ull a,o,x,la,lo,lx;
	node(){a=la=V,o=lo=x=lx=0;}
	//注意，为了方便，区间与的懒标记记录的是保留的位
}s[N<<2];
struct P{
	ull a,o,x;
	P(ull _a,ull _o,ull _x){a=_a,o=_o,x=_x;}
	P(){a=o=x=0;}
}c,op[N];
int n,m,q,x,y,p;
ull v,a[N];
bool T;
string str;
inline void newnode(int k,int l){
	ull x;cin>>x,a[l]=s[k].a=s[k].o=s[k].x=x;
}
inline void chnode(int k,int len,ull w,P c){
    //上文分讨的更改方式（建议仔细理解）
    s[k].a&=~(w^(w&c.a)),s[k].o&=~(w^(w&c.a)),s[k].x&=~(w^(w&c.a));
	s[k].la&=~(w^(w&c.a)),s[k].lo&=~(w^(w&c.a)),s[k].lx&=~(w^(w&c.a)),
	s[k].a|=c.o,s[k].o|=c.o,len&1?s[k].x|=c.o:s[k].x&=~c.o;
	s[k].la|=c.o,s[k].lo|=c.o,s[k].lx&=~c.o;
	ull a=s[k].a,o=s[k].o;
	s[k].a=(a&~c.x)|((~o)&c.x),s[k].o=(o&~c.x)|((~a)&c.x);
	s[k].x^=len&1?c.x:0,s[k].lx^=c.x;
}
inline P merge(P x,P y){
	return {x.a&y.a,x.o|y.o,x.x^y.x};
}
inline void pushup(int k){
	s[k].a=s[ls].a&s[rs].a,s[k].o=s[ls].o|s[rs].o,s[k].x=s[ls].x^s[rs].x;
}
inline void pushdown(int k,int l,int r){
	chnode(ls,mid-l+1,~s[k].la,{s[k].la,s[k].lo,s[k].lx});
	chnode(rs,r-mid,~s[k].la,{s[k].la,s[k].lo,s[k].lx});
	s[k].la=V,s[k].lo=s[k].lx=0;
}
void build(int k,int l,int r){
	if(l==r)return newnode(k,l);
	build(ls,l,mid),build(rs,mid+1,r);
	pushup(k);
}
void change(int k,int l,int r){
	if(x<=l&&r<=y)return chnode(k,r-l+1,c.a,{c.a&v,c.o&v,c.x&v});
	pushdown(k,l,r);
	if(x<=mid)change(ls,l,mid);
	if(y>mid)change(rs,mid+1,r);
	pushup(k);
}
P ask(int k,int l,int r){
	if(x<=l&&r<=y)return {s[k].a,s[k].o,s[k].x};
	P _ls(V,0,0),_rs(V,0,0);pushdown(k,l,r);
	if(x<=mid)_ls=ask(ls,l,mid);
	if(y>mid)_rs=ask(rs,mid+1,r);
	return merge(_ls,_rs);
}
inline ull get(P x){
	return (x.a&c.a)|(x.o&c.o)|(x.x&c.x);//拼起来
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m>>q,build(1,1,n);
	for(int i=1;i<=m;i++){
		cin>>str;
		for(int j=0;j<64;j++){
			if(str[j]=='A')op[i].a|=1ull<<j;
			if(str[j]=='O')op[i].o|=1ull<<j;
			if(str[j]=='X')op[i].x|=1ull<<j;
		}//维护每个自定义操作的每种运算的范围
	}
	while(q--){
		cin>>T>>x>>y>>p,c=op[p];
		if(T)cin>>v,change(1,1,n);
		else cout<<get(ask(1,1,n))<<'\n';
	}
	return 0;
}
```
