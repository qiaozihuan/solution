显然，此题由 LCT 维护。

## Q1：如何求解 $E(u,v)$
首先我们要先明确期望值 $E(u,v)$ 到底是什么。  
简单来说，$E(u,v)$ 等于 $road(u,v)$ 上所有子段和之和（包括单点的情况）除以所有子段个数。

求所有子段个数很简单。设 $road(u,v)$ 的长度为 $len$，则有 $len+len\times(len-1)/2$ 段。

求所有子段和之和就有点复杂了。我们可以把一棵子树看作一个序列（如图）。那么我们对比左右子树答案之和可以发现：左子树部分增加了 $size_{rs}+1$ 倍的蓝色倒三角部分；右子树部分增加了 $size_{ls}+1$ 倍的黄色正三角部分；中间部分增加了 $(size_{rs}+1)\times(size_{ls}+1)$ 倍的 $val_{rt}$。
![](https://cdn.luogu.com.cn/upload/image_hosting/gv3ywfgz.png)

由此，我们可以维护四个值：子树总和 $sum$，正三角和 $lsum$，倒三角和 $rsum$ 以及子段和之和 $ans$。

$$sum_{rt}=sum_{ls}+sum_{rs}+val_{rt}$$
$$lsum_{rt}=(size_{rs}+1)\times(sum_{ls}+val_{rt})+lsum_{ls}+lsum_{rs}$$
$$rsum_{rt}=(size_{ls}+1)\times(sum_{rs}+val_{rt})+rsum_{ls}+rsum_{rs}$$
$$ans_{rt}=ans_{ls}+ans_{rs}+(size_{ls}+1)\times lsum_{rs}+(size_{rs}+1)\times rsum_{ls}+(size_{rs}+1)\times(size_{ls}+1)\times val_{rt}$$

## Q2：区间增加 $x$ 时，如何更新数据
不难想到，令 $calc(x)=(1+x)\times x\div 2$，则前三个值的更新方式为：
$$sum_{rt}=sum_{rt}+size_{rt}\times x$$
$$lsum_{rt}=lsum_{rt}+calc(size_{rt})\times x$$
$$rsum_{rt}=rsum_{rt}+calc(size_{rt})\times x$$

然而 $ans$ 就比较难求了。我们可以通过找规律发现，每一段长度为 $len$ 序列中，第 $i$ 项会被计算 $i\times (len-i+1)$ 次。因此有：
$$ans_{rt}=ans_{rt}+x\times(1\times size_{rt}+2\times (size_{rt}-1)+...+i\times(size_{rt}-i+1)+...+(size_{rt}-1)\times 2+size_{rt}\times 1)$$
经化简（运用到小学奥数以及平方和公式等，化简过程其他题解的 dalao 解释的应该挺清楚了，本蒟蒻就不献丑了）得：
$$
ans_{rt}=ans_{rt}+x\times size_{rt}\times(size_{rt}+1)\times(size_{rt}+2)\div 6
$$

温馨提醒：每次区间翻转时记得 $swap(lsum,rsum)$。

## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define ls(k) T[k].son[0]
#define rs(k) T[k].son[1]
#define fa(k) T[k].fa
using namespace std;
const int N=5e4+5;
int n,m;
struct node{int val,sz,fa,son[2],rev,tag,lsum,rsum,sum,ans;}T[N];

bool get(int x){return x==rs(fa(x));}
bool IsRoot(int x){return x!=ls(fa(x))&&x!=rs(fa(x));}
int calc(int x){return (1+x)*x/2;}
void add(int k,int x){
	T[k].tag+=x,T[k].val+=x;
	T[k].sum+=x*T[k].sz,T[k].lsum+=calc(T[k].sz)*x,T[k].rsum+=calc(T[k].sz)*x;
	T[k].ans+=(T[k].sz*(T[k].sz+1)*(T[k].sz+2))/6*x;
}
void pushdown(int k){
	if(!k) return;
	if(T[k].rev){
		if(ls(k)) T[ls(k)].rev^=1,swap(T[ls(k)].lsum,T[ls(k)].rsum);
		if(rs(k)) T[rs(k)].rev^=1,swap(T[rs(k)].lsum,T[rs(k)].rsum);
		swap(ls(k),rs(k));
		T[k].rev=0;
	}if(T[k].tag){
		int x=T[k].tag;
		if(ls(k)) add(ls(k),x);
		if(rs(k)) add(rs(k),x);
		T[k].tag=0;
	}
}
void update(int k){
	int ls=ls(k),rs=rs(k);
	T[k].sz=T[ls].sz+T[rs].sz+1;
	T[k].sum=T[ls].sum+T[rs].sum+T[k].val;
	int lsz=T[ls].sz+1,rsz=T[rs].sz+1;
	T[k].lsum=rsz*(T[ls].sum+T[k].val)+T[ls].lsum+T[rs].lsum;
	T[k].rsum=lsz*(T[rs].sum+T[k].val)+T[ls].rsum+T[rs].rsum;
	T[k].ans=T[ls].ans+T[rs].ans+lsz*T[rs].lsum+rsz*T[ls].rsum+lsz*rsz*T[k].val;
}

void rotate(int x){
	int y=fa(x),z=fa(y),d=get(x);
	if(!IsRoot(y)) T[z].son[get(y)]=x;
	T[y].son[d]=T[x].son[d^1],fa(T[x].son[d^1])=y;
	T[x].son[d^1]=y,fa(y)=x,fa(x)=z;
	update(y),update(x);
}
void Clear_tag(int x){if(!IsRoot(x))Clear_tag(fa(x));pushdown(x);}
void Splay(int x){
	Clear_tag(x);
	while(!IsRoot(x)){
		int y=fa(x);
		if(!IsRoot(y)) rotate(get(x)^get(y)?x:y);
		rotate(x);
	}
}
void Access(int x){int y=0;while(x)Splay(x),rs(x)=y,update(x),y=x,x=fa(x);}
void BeRoot(int x){Access(x);Splay(x);T[x].rev^=1,swap(T[x].lsum,T[x].rsum);}
int find(int x){
	Access(x),Splay(x);
	while(ls(x)) x=ls(x);
	Splay(x);return x;
}
void Link(int x,int y){
	if(find(x)==find(y)) return;
	BeRoot(x),fa(x)=y;
}
void Cut(int x,int y){
	BeRoot(x),Access(y),Splay(y);
	if(x!=ls(y)||rs(x)) return;
	ls(y)=fa(x)=0;
}
void modify(int x,int y,int d){
	if(find(x)!=find(y)) return;
	BeRoot(x),Access(y),Splay(y);
	add(y,d);
}
void E(int x,int y){
	if(find(x)!=find(y)){cout<<"-1\n";return;}
	BeRoot(x),Access(y),Splay(y);
	int p=T[y].ans,q=T[y].sz+T[y].sz*(T[y].sz-1)/2;
	int k=__gcd(p,q);
	cout<<p/k<<'/'<<q/k<<'\n';
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>T[i].val,T[i].lsum=T[i].rsum=T[i].sum=T[i].ans=T[i].val;
	int op,u,v,d;
	for(int i=1;i<n;i++) cin>>u>>v,BeRoot(u),fa(u)=v;
	while(m--){
		cin>>op>>u>>v;
		if(op==1) Cut(u,v);
		if(op==2) Link(u,v);
		if(op==3) cin>>d,modify(u,v,d);
		if(op==4) E(u,v);
	}
	return 0;
}
/*
6 9
1 1 4 5 1 4
1 3
2 4
3 5
1 2
2 6
4 3 2
1 1 2
4 4 6
2 4 5
4 1 2
1 3 5
2 1 2
3 3 4 5
4 3 6

19/6
31/6
91/15
62/5
*/
```
