经过了一个下午的辛酸使这题成为蒟蒻第一篇不看题解 A 掉的黑。但是感觉有可能会掉，什么时候掉紫了踢我一下。

[前情回顾](https://www.luogu.com.cn/problem/P5621)，双倍经验，没做过可以顺便 A 了。

在上面的题目中我们成功解决了四维偏序求最大值的问题，那么这道题仅仅只是在上面的题上新增了一个计数。

显然此时我们需要开两个数组，$f_i$ 存储最大值，$g_i$ 计数。

同时在其他佬的代码基础上我们会有一些简单的码量优化。

判重、离散这些不说了。

---

首先我们看增加计数后我们会有哪些东西需要改变。

第一个想到的应该是 dp 数组的更新。

- 对于 $i$，如果 $f_j+v_i>f_i$，那么不需要管 $g$，直接用 $j$ 更新 $i$；

- 如果 $f_j+v_i=f_i$，那么代表我们既可以从之前的那条路到 $i$，也可以从新路 $j$ 转到 $i$。所以我们的计数数组 $g_i\leftarrow g_i+g_j$。

然后就能想到答案也是这么更新的，因为你最后经过的一个点也不确定。

比较难想到（或者只是对我而言？）的是树状数组的更新和求值也要这么更新。具体地原因应该很容易想到，留给读者思考。

我们发现上面的东西更改是类似甚至一样的，所以我们可以定义一个函数来降低我们的码量，并配合我们可爱的 STL `pair` 来简洁码风。

---

闲话：调到最后发现是离散化写挂了。

```cpp
#include <bits/stdc++.h>
#define int long long
#define lowbit(x) ((x)&(-x))
#define fi first
#define se second

using namespace std;
typedef pair<int,int> pii;//把两个 dp 数组合成 pair 类型，第一位是最大值，第二位是计数
const int N=8e4,mod=998244353;

inline int read(){
	int x=0,f=1;char ch=getchar();
	for(;ch<'0'||ch>'9';ch=getchar())if(ch=='-')f=-1;
	for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<1)+(x<<3)+(ch^48);
	return x*f;
}

inline void write(int x){
	if(x<0){putchar('-');x=-x;}
	if(x>9)write(x/10);
	putchar(x%10+'0');
	return;
}

int cdqn,n=0,tMp,lsh[N+5],m=0;
pii dp[N+5],gs[N+5],ans={0,0};//最大值，计数 
struct Node{
	int a,b,c,d,v,id;
	bool lf;
}a[N+5],b[N+5],c1[N+5],c2[N+5];

inline void Max(pii &x,pii y){//用 y 更新 x 
	if(y.fi>x.fi)x=y;
	else if(y.fi==x.fi)x.se=(x.se+y.se)%mod;
	return;
}

inline void cmx(int p,pii x){
	for(;p<=m;p+=lowbit(p))Max(gs[p],x);
	return;
}

inline pii gmx(int p){
	pii ret={0,0};
	for(;p;p-=lowbit(p))Max(ret,gs[p]);
	return ret;
}

inline void cgs(int p){
	for(;p<=m;p+=lowbit(p))gs[p]={0,0};
	return;
}

inline bool cmp1(Node x,Node y){
	return (x.a^y.a?x.a<y.a:(x.b^y.b?x.b<y.b:(x.c^y.c?x.c<y.c:(x.d^y.d?x.d<y.d:x.v>y.v))));
}

inline bool cmp2(Node x,Node y){
	return (x.b^y.b?x.b<y.b:(x.c^y.c?x.c<y.c:(x.d^y.d?x.d<y.d:x.a<y.a)));
}

inline bool cmp3(Node x,Node y){
	return (x.c^y.c?x.c<y.c:(x.d^y.d?x.d<y.d:(x.a^y.a?x.a<y.a:x.b<y.b)));
}

inline void Disc(){
	for(int i=1;i<=n;i++)lsh[++m]=b[i].d;
	sort(lsh+1,lsh+m+1);
	m=unique(lsh+1,lsh+m+1)-lsh-1;
	for(int i=1;i<=n;i++)b[i].d=lower_bound(lsh+1,lsh+m+1,b[i].d)-lsh;
	return;
}

inline void cdq2(int l,int r){
	if(l==r)return;
	int mid=(l+r)>>1,pl=l,pr=mid+1;
	cdq2(l,mid);
	for(int i=l;i<=r;i++)c1[i]=c2[i];
	sort(c1+pl,c1+mid+1,cmp3);
	sort(c1+pr,c1+r+1,cmp3);
	while(pl<=mid&&pr<=r){
		if(c1[pl].c<=c1[pr].c){
			if(c1[pl].lf)cmx(c1[pl].d,dp[c1[pl].id]);
			pl++;
		}else{
			if(!c1[pr].lf){
				pii mx=gmx(c1[pr].d);
				mx.fi+=c1[pr].v;
				Max(dp[c1[pr].id],mx);
			}
			pr++;
		}
	}
	for(;pr<=r;pr++){
		if(c1[pr].lf)continue;
		pii mx=gmx(c1[pr].d);
		mx.fi+=c1[pr].v;
		Max(dp[c1[pr].id],mx);
	}
	for(int i=l;i<pl;i++)if(c1[i].lf)cgs(c1[i].d);
	cdq2(mid+1,r);
	return;
}

inline void cdq1(int l,int r){
	if(l==r)return;
	int mid=(l+r)>>1;
	cdq1(l,mid);
	for(int i=l;i<=r;i++){
		c2[i]=b[i];
		c2[i].lf=(i<=mid);
	}
	sort(c2+l,c2+r+1,cmp2);
	cdq2(l,r);
	cdq1(mid+1,r);
	return;
}

signed main(){
	cdqn=read();tMp=read();
	for(int i=1;i<=cdqn;i++)a[i]={read(),read(),read(),read(),read(),0,0};
	sort(a+1,a+cdqn+1,cmp1);
	for(int i=1;i<=cdqn;i++){
		if((a[i].a^b[n].a)||(a[i].b^b[n].b)||(a[i].c^b[n].c)||(a[i].d^b[n].d))b[++n]=a[i];
		else if(a[i].v>0)b[n].v+=a[i].v;
	}
	Disc();
	for(int i=1;i<=n;i++){
		b[i].id=i;
		dp[i]={b[i].v,1};
	}
	cdq1(1,n);
	for(int i=1;i<=n;i++)Max(ans,dp[i]);
	write(ans.fi);
	puts("");
	write(ans.se);
	return 0;
}
```

~~个人认为代码还是很简洁的？~~

其实还有 [另一个双倍经验](https://www.luogu.com.cn/problem/P3769)。
