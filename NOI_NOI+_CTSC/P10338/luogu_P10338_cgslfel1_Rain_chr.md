想得很顺，是一道中等思维题。

来观察抽奖操作：

设当前有 $x$ 张彩票，$y$ 张中奖，那么一次抽奖抽到中奖的概率显然是 $\frac{y}{x}$。因为我们抽出来的彩票不放回去，所以现在的彩票箱中还有 $x-1$ 张彩票，期望有 $y-\frac{y}{x}$ 张中奖。我们再尝试进行一次抽奖操作，抽到中奖的概率是：

$$\frac{y-\frac{y}{x}}{x-1}=\frac{y(1-\frac{1}{x})}{x-1}=\frac{y\times\frac{x-1}{x}}{x-1}=\frac{y}{x}$$ 

这时候，我们惊奇的发现，抽奖不改变抽出彩票的概率！

但是有一种情况例外，那就是全部抽完，那么此时抽出彩票的概率就变成 0 了。

那么现在我们再来看看这几种操作：

1. 如果没有抽完，单点答案加上 $c\times \frac{y}{x}$；如果抽完了，单点答案加上 $y$

2. 区间查询答案

3. 单点修改彩票的数量

如果保证没有抽完操作，那么我们可以直接维护矩阵乘法，向量里维护 $ans,\frac{y}{x}$ 即可。操作 1 可以直接将答案加上 $c\times \frac{y}{x}$，是矩阵乘法基本操作，转移矩阵留给读者自己推，操作 3 去暴力重构修改即可。

但是问题是，抽完之后概率就不是 $\frac{y}{x}$ 了，这样我们矩阵乘法无法维护。

事实上，可以发现抽完次数不会超过 $O(n+q)$ 次，我们可以维护彩票数量的最小值，每次判断是否有抽完的，有就暴力修改重构。

最后记得拆矩阵维护。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=3e5+10;
const int mod=1e9+7;
int ksm(int a,int b)
{
	int ans=1;
	while(b)
	{
		if(b&1) ans=ans*a%mod;
		a=a*a%mod,b>>=1;
	}
	return ans;
}
void add(int &x,int y){x=x+y>=mod?x+y-mod:x+y;}
struct Vector
{
	int a0,a1,a2;
	Vector(){a0=a1=a2=0;}
	Vector(int x,int y,int z){a0=x,a1=y,a2=z;}
	Vector operator+(const Vector& y) const {return (Vector){a0+y.a0>=mod?a0+y.a0-mod:a0+y.a0,a1+y.a1>=mod?a1+y.a1-mod:a1+y.a1,a2+y.a2>=mod?a2+y.a2-mod:a2+y.a2};}
}t[N<<2];
struct Matrix
{
	int a01,a21;
	inline void init(){a01=a21=0;}
	Vector operator*(const Vector& y) const
	{
		return (Vector){(y.a0+a01*y.a1)%mod,y.a1,(a21*y.a1+y.a2)%mod};
	}
	Matrix operator*(const Matrix& y) const
	{
		return (Matrix){a01+y.a01>=mod?a01+y.a01-mod:a01+y.a01,a21+y.a21>=mod?a21+y.a21-mod:a21+y.a21};
	}
}tag[N<<2];
bitset<(N<<2)> use;
struct node
{
	int x,p;
	node operator+(const int& y) const
	{
		if(x==1e9) return (node){x,p};
		return (node){x+y>=mod?x+y-mod:x+y,p};
	}
 	node operator*(const node& y) const
	{
		if(x>y.x) return y;
		else return (node){x,p};
	}
}Min[N<<2];
int ad[N<<2];
void pushup(int x)
{
	t[x]=t[x<<1]+t[x<<1|1];
	Min[x]=Min[x<<1]*Min[x<<1|1];
}
void pushdown(int x)
{
	if(use[x])
	{
		Min[x<<1]=Min[x<<1]+ad[x],Min[x<<1|1]=Min[x<<1|1]+ad[x];
		add(ad[x<<1],ad[x]),add(ad[x<<1|1],ad[x]);
		ad[x]=0;
		t[x<<1]=tag[x]*t[x<<1],t[x<<1|1]=tag[x]*t[x<<1|1];
		tag[x<<1]=tag[x]*tag[x<<1],tag[x<<1|1]=tag[x]*tag[x<<1|1];
		tag[x].init();
		use[x]=0,use[x<<1]=use[x<<1|1]=1;
	}
}
void build(int x,int l,int r)
{
	tag[x].init();
	if(l==r)
	{
		int A,B;
		cin>>A>>B;
		t[x].a1=A*ksm(A+B,mod-2)%mod,t[x].a2=A;
		Min[x]=(node){A+B,l};
	}
	else
	{
		int mid=(l+r)>>1;
		build(x<<1,l,mid),build(x<<1|1,mid+1,r);
		pushup(x);
	}
}
node query_min(int x,int l,int r,int L,int R)
{
	if(L<=l&&r<=R) return Min[x];
	else
	{
		pushdown(x);
		int mid=(l+r)>>1;
		if(L<=mid&&mid+1<=R) return query_min(x<<1,l,mid,L,R)*query_min(x<<1|1,mid+1,r,L,R);
		else if(L<=mid) return query_min(x<<1,l,mid,L,R);
		else return query_min(x<<1|1,mid+1,r,L,R);
	}
}
void del(int x,int l,int r,int pos)
{
	if(l==r)
	{
		Min[x].x=1e9;
		add(t[x].a0,t[x].a2),t[x].a1=0,t[x].a2=0;		
	}
	else
	{
		pushdown(x);
		int mid=(l+r)>>1;
		if(pos<=mid) del(x<<1,l,mid,pos);
		else del(x<<1|1,mid+1,r,pos);
		pushup(x);
	}
}
void update(int x,int l,int r,int pos,int v1,int v2)
{
	if(l==r)
	{
		if(Min[x].x==1e9)
		{
			Min[x].x=v2;
			t[x].a2=v1;
		}
		else
		{
			add(Min[x].x,v2);
			add(t[x].a2,v1);
		}
		t[x].a1=t[x].a2*ksm(Min[x].x,mod-2)%mod;
	}
	else
	{
		pushdown(x);
		int mid=(l+r)>>1;
		if(pos<=mid) update(x<<1,l,mid,pos,v1,v2);
		else update(x<<1|1,mid+1,r,pos,v1,v2);
		pushup(x);
	}
}
void update_Matrix(int x,int l,int r,int L,int R,const Matrix& v) 
{
	if(L<=l&&r<=R) t[x]=v*t[x],tag[x]=v*tag[x],add(ad[x],v.a21),Min[x]=Min[x]+v.a21,use[x]=1;
	else
	{
		pushdown(x);
		int mid=(l+r)>>1;
		if(L<=mid) update_Matrix(x<<1,l,mid,L,R,v);
		if(mid+1<=R) update_Matrix(x<<1|1,mid+1,r,L,R,v);
		pushup(x);
	}
}
int query(int x,int l,int r,int L,int R)
{
	if(L<=l&&r<=R) return t[x].a0;
	else
	{
		pushdown(x);
		int mid=(l+r)>>1,k=0;
		if(L<=mid) add(k,query(x<<1,l,mid,L,R));
		if(mid+1<=R) add(k,query(x<<1|1,mid+1,r,L,R));
		return k;
	}
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int n,q;
	cin>>n>>q;
	build(1,1,n);
	while(q--)
	{
		int op,x,y,v;
		cin>>op>>x>>y;
		if(op==1)
		{
			cin>>v;
			node k;
			while((k=query_min(1,1,n,x,y)).x<=v) del(1,1,n,k.p);
			Matrix V;
			V.a01=v,V.a21=mod-v;
			update_Matrix(1,1,n,x,y,V);
		}
		if(op==2) cout<<query(1,1,n,x,y)<<'\n';
		if(op==3)
		{
			cin>>v;
			v+=y;
			update(1,1,n,x,y,v);
		}
	}
	return 0;	
}
```
