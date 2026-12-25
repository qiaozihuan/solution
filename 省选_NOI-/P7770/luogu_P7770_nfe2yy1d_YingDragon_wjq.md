题目要求我们在线求这一串东西：$\sum\limits_{i=l}^{r-1}|x-a_i|\times|x-a_{i+1}|$。

考虑直接将 $|x-a_i|\times|x-a_{i+1}|$ 的结果分情况讨论，不难发现当 $x$ 同时大于或者小于 $a_i$ 和 $a_{i+1}$ 时，结果为 $x^2-(a_i+a_{i+1})+a_ia_{i+1}$，否则取这个结果的相反数。

然后我们继续思考，不难看出我们只需要知道这个式子的正负，自变量 $x$ 是什么以及它的所有二次项系数和、一次项系数和、常数即可求得区间 $[l,r]$ 内的这个值的和。

考虑使用可持久化线段树维护，我们对序列 $a$ 排序得到序列 $b$ 并进行离散化，并将离散化之后的编号作为时间戳（也就是可持久化线段树的每个根），此时每个根 $root_i$ 下的权值线段树存的信息就是一个满足 $b_i\leq k < b_{i+1}$ 的数 $k$ 代入原式之后的那一堆信息（前文提到的那几个）。查询二分一下找到合适的根即可。

以下就是代码了，如有雷同，纯属巧合。即使它和[这篇题解](https://www.luogu.com.cn/article/2kw9ok6l)的代码很像，但我真的是自己写的。

一定要多取模！不要开 `long long`！数组要开够！~~（虽然隔壁题解可以开很小，而我的达芬开小一点都不对）~~

~~别问我为什么这么说。~~

```cpp
#include<bits/stdc++.h>
#define N 300005
//#define int long long
#define endl '\n'
#define mod 1000000007
#define L t[p].ls
#define R t[p].rs
using namespace std;

int n,m,a[N],tot,root[N],num[N];
struct tree{
	int ls,rs,erci,yici,chang;
//简单易懂的中式变量名（二次、一次、常）
}t[N*50];
//这里要开够，不过只要比40大一点点其实也可以，但是不能是40（你可以自己思考一下）

struct node{
	int num,id;
}b[N];

bool cmp(node a,node b){
	return a.num<b.num;
}
void push_up(int p){
	t[p].erci=(t[L].erci+t[R].erci)%mod;
	t[p].yici=(t[L].yici+t[R].yici)%mod;
	t[p].chang=(t[L].chang+t[R].chang)%mod;
}
void build(int &p,int l,int r){
	p=++tot;
	if(l==r){
		t[p].erci=1;
		t[p].yici=((0ll-a[l]-a[l+1])%mod+mod)%mod;
		t[p].chang=1ll*a[l]*a[l+1]%mod;
		return;
	}
	int mid=l+r>>1;
	build(L,l,mid);
	build(R,mid+1,r);
	push_up(p);
}
void change(int &p,int v,int l,int r,int pos){
	p=++tot;
	t[p]=t[v];
	if(l==r){
		t[p].erci=(mod-t[v].erci)%mod;
		t[p].yici=(mod-t[v].yici)%mod;
		t[p].chang=(mod-t[v].chang)%mod;
		return;
	}
	int mid=l+r>>1;
	if(pos<=mid) change(L,t[v].ls,l,mid,pos);
	else change(R,t[v].rs,mid+1,r,pos);
	push_up(p);
}
tree query(int p,int l,int r,int ql,int qr){
	if(ql<=l&&r<=qr) return t[p];
	int mid=l+r>>1;
	if(qr<=mid) return query(L,l,mid,ql,qr);
	if(ql>mid) return query(R,mid+1,r,ql,qr);
	tree ans,lt=query(L,l,mid,ql,qr),rt=query(R,mid+1,r,ql,qr);
	ans.erci=((0ll+lt.erci+rt.erci)%mod+mod)%mod;
	ans.yici=((0ll+lt.yici+rt.yici)%mod+mod)%mod;
	ans.chang=((0ll+lt.chang+rt.chang)%mod+mod)%mod;
	return ans;
}

signed main()
{
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++){
		scanf("%d",&a[i]);
		b[i].num=a[i];
		b[i].id=i;
	}
	build(root[0],1,n-1);
	sort(b+1,b+n+1,cmp);
	for(int i=1;i<=n;i++){
		num[i]=b[i].num;
	}
	for(int i=1;i<=n;i++){
		int tmp=b[i].id;
		root[i]=root[i-1];
		if(tmp>1) change(root[i],root[i],1,n-1,tmp-1);
		if(tmp<n) change(root[i],root[i],1,n-1,tmp);
	}
	int ans=0;
	while(m--){
		int x,l,r;
		scanf("%d%d%d",&x,&l,&r);
		x^=ans;
		l^=ans;
		r^=ans;
		int tmp=upper_bound(num+1,num+n+1,x)-num-1;
		tree tt=query(root[tmp],1,n-1,l,r-1);
		ans=((((0ll+1ll*x*x%mod*tt.erci%mod+1ll*x*tt.yici%mod)%mod+mod)%mod+tt.chang)%mod+mod)%mod;
		printf("%d\n",ans);
	}
	return 0;
}
```
