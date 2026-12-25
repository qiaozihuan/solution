#### [P5217 贫穷](https://www.luogu.com.cn/problem/P5217)

用 FHQ-Treap 解决，按照排名来分裂 。

首先，明确一点，原序列中的第 $i$ 个元素在平衡树中的下标也为 $i$。

Treap 维护以下信息：

```c++
struct node{
	int l,r,val,rnd,siz,cnt,tag,fa;
	bool flag;
}a[N<<1];
```

依次表示左儿子下标，右儿子下标，这个节点代表的字母，Treap 的随机值，该节点为根的树的大小，该节点为根的树内节点包含的字母的状压值，区间翻转的懒惰标记，该节点的父亲（没有的话为空），这个点是否被删除。

**操作一：**

分裂成两颗，然后和新节点合并。

```c++
cin>>x>>c;
split(root,x,rt1,rt2);
root=merge(merge(rt1,New(c-'a')),rt2);
```

**操作二：**

分裂成三颗，把左右两颗合并，记得给被删除的节点打上标记，后面有用。

```c++
cin>>x;
split(root,x,rt1,rt2);
split(rt1,x-1,rt1,rt3);
a[rt3].flag=1;
root=merge(rt1,rt2);
```

**操作三：**

区间翻转，分裂成三颗，然后给对应的打上标记即可。

```c++
cin>>x>>y;
split(root,y,rt1,rt3);
split(rt1,x-1,rt1,rt2);
a[rt2].tag^=1;
root=merge(merge(rt1,rt2),rt3);
```

**操作四：**

首先，根据标记判断那个节点有没有被删除。

若没有被删除，就是找到下标为 $x$ 的节点的排名。

注意，由于有区间翻转操作，需要先从 $x$ 递归到 $root$，从上往下依次标记下传。

```c++
void down(int k){//依次下放 
	if(a[k].fa) down(a[k].fa);
	push_down(k);
}
int find(int x){//节点x的排名 
	down(x);//因为和结构有关，所以要先下传标记. 
	int ans=a[a[x].l].siz+1;
	while(a[x].fa){
		if(a[a[x].fa].r==x) ans+=a[a[x].fa].siz-a[x].siz;
		x=a[x].fa;
	}
	return ans;
}
//主函数内：
cin>>x;
if(a[x].flag) cout<<"0\n";
else cout<<find(x)<<"\n";
```

**操作五：**

查找第 $x$ 大，记得在查找前先下传标记。

```c++
int kth(int x,int k){
	while(1){
		push_down(x);//下传标记
		if(a[a[x].l].siz>=k) x=a[x].l;
		else if(a[a[x].l].siz+1==k) return x;
		else k-=1+a[a[x].l].siz,x=a[x].r;
	}
}
//主函数内：
cin>>x;
cout<<(char)(a[kth(root,x)].val+'a')<<"\n"; 
```

**操作六：**

先分裂出来对应的区间。

查找其根节点的状压变量二进制下一的个数即可。

```c++
cin>>x>>y;
split(root,y,rt1,rt3);
split(rt1,x-1,rt1,rt2);
cout<<__builtin_popcount(a[rt2].cnt)<<"\n";
root=merge(merge(rt1,rt2),rt3);
```



#### 代码：

```c++
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=1e5+5;
struct node{
	int l,r,val,rnd,siz,cnt,tag,fa;
	bool flag;
}a[N<<1];
int tot;
int New(int id){
	a[++tot].rnd=rand()*rand();
	a[tot].siz=1;
	a[tot].val=id;
	a[tot].cnt=(1<<id); 
	return tot;
}
void push_up(int k){
	if(a[k].l) a[a[k].l].fa=k;
	if(a[k].r) a[a[k].r].fa=k;
	a[k].siz=a[a[k].l].siz+a[a[k].r].siz+1;
	a[k].cnt=a[a[k].l].cnt|a[a[k].r].cnt|(1<<a[k].val);
}
void push_down(int k){
	if(!a[k].tag) return;
	if(a[k].l) a[a[k].l].tag^=1;
	if(a[k].r) a[a[k].r].tag^=1;
	swap(a[k].l,a[k].r);
	a[k].tag=0;
}
void down(int k){//依次下放 
	if(a[k].fa) down(a[k].fa);
	push_down(k);
}
void split(int now,int k,int &x,int &y){
	if(!now){
		x=y=0;
		return;
	}
	push_down(now);
	if(a[a[now].l].siz>=k){
		y=now;split(a[now].l,k,x,a[y].l);
	}
	else{
		x=now;split(a[now].r,k-1-a[a[now].l].siz,a[x].r,y);
	}
	push_up(now);
}
int merge(int x,int y){
	if(!x||!y) return x+y;
	if(a[x].rnd<a[y].rnd){
		push_down(x);a[x].r=merge(a[x].r,y);
		push_up(x);return x;
	}
	else{
		push_down(y);a[y].l=merge(x,a[y].l);
		push_up(y);return y;
	}
}
int find(int x){//节点x的排名 
	down(x);//因为和结构有关，所以要先下传标记. 
	int ans=a[a[x].l].siz+1;
	while(a[x].fa){
		if(a[a[x].fa].r==x) ans+=a[a[x].fa].siz-a[x].siz;
		x=a[x].fa;
	}
	return ans;
}
int kth(int x,int k){
	while(1){
		push_down(x);
		if(a[a[x].l].siz>=k) x=a[x].l;
		else if(a[a[x].l].siz+1==k) return x;
		else k-=1+a[a[x].l].siz,x=a[x].r;
	}
}
string s;
int n,m,root,rt1,rt2,rt3,rt4;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	srand(time(0));
	cin>>n>>m>>s;s=' '+s;
	for(int i=1;i<=n;i++){
		root=merge(root,New(s[i]-'a'));
	}
	int x,y;
	char opt,c;
	while(m--){
		cin>>opt;
		if(opt=='I'){
			cin>>x>>c;
			split(root,x,rt1,rt2);
			root=merge(merge(rt1,New(c-'a')),rt2);
		}
		if(opt=='D'){
			cin>>x;
			split(root,x,rt1,rt2);
			split(rt1,x-1,rt1,rt3);
			a[rt3].flag=1;
			root=merge(rt1,rt2);
		}
		if(opt=='R'){
			cin>>x>>y;
			split(root,y,rt1,rt3);
			split(rt1,x-1,rt1,rt2);
			a[rt2].tag^=1;
			root=merge(merge(rt1,rt2),rt3);
		} 
		if(opt=='P'){
			cin>>x;
			if(a[x].flag) cout<<"0\n";
			else cout<<find(x)<<"\n";
		}
		if(opt=='T'){
			cin>>x;
			cout<<(char)(a[kth(root,x)].val+'a')<<"\n"; 
		}
		if(opt=='Q'){
			cin>>x>>y;
			split(root,y,rt1,rt3);
			split(rt1,x-1,rt1,rt2);
			cout<<__builtin_popcount(a[rt2].cnt)<<"\n";
			root=merge(merge(rt1,rt2),rt3);
		}
	}
	return 0;
}
```
