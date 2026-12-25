这道题我们第一眼并不好求解，一堆一次函数改来改去，加来加去的，一点都不好处理。

但是看到区间询问，我们可以凭借丰富的做题经验发现这应该是一道数据结构的题。

经过我们一番思考，直接放弃树状数组和线段树，考虑使用分块求解。

首先，这种题目，我们必定需要维护凸包，那我们列一下式子看看维护什么凸包。
$$
y=s+z\times(x-t)
$$
我们拆开并整理。
$$
y=zx+s-zt
$$
那我们将每一个一次函数视为在平面上的 $(z,s-zt)$ 的点，维护凸包之后每一次询问就是求斜率为 $T$ 的切线，显然维护上凸包。

那我们对于每一块维护一个凸包，每一次修改暴力重建凸包即可。

其他题解的修改都是重新对于点集排序，导致跑的效率并不高，但是真的需要重新排序吗？

我们考虑对于每一块，修改时只修改一个一次函数，而原来块内的点集有序，因此我们考虑使用一个类似于冒泡排序的方式去给块内点集排序，这样在修改部分可以少掉一个 $\log$ 的时间复杂度。

这样的代码是目前你谷的最优解。

```c++
#include<bits/stdc++.h>
#define int long long
#define Nxt puts("")
#define Spa putchar(32)
#define Pline puts("------------------------------")
namespace FastIO{
	inline int read(int &a){
		char c=getchar();
		int f=1;
		a=0;
		while(!isdigit(c)){
			if(c=='-')f=-1;
			c=getchar();
		}
		while(isdigit(c)){
			a=(a<<1)+(a<<3)+(c^48);
			c=getchar();
		}
		return a=a*f;
	}
	inline int read(){
		char c=getchar();
		int f=1,a=0;
		while(!isdigit(c)){
			if(c=='-')f=-1;
			c=getchar();
		}
		while(isdigit(c)){
			a=(a<<1)+(a<<3)+(c^48);
			c=getchar();
		}
		return a*f;
	}
	inline void write(int x){
		if(x<0)putchar('-'),x=-x;
		std::stack<int>st;
		do{
		   st.push(x%10);
		   x/=10;
		}while(x);
		while(!st.empty())putchar(st.top()+'0'),st.pop();
		return ;
	}
	inline void tomax(int &a,int b){
		if(a<b)a=b;
		return ;
	}
	inline void tomin(int &a,int b){
		if(a>b)a=b;
		return ;
	}
}
using namespace FastIO;
using namespace std;
const int N=1e5+5,M=400,inf=1e18;
int n,m,B;
int id[N],L[M],R[M];
struct Node{
	int x,y,id;
	Node(int a=0,int b=0,int c=0){x=a,y=b,id=c;}
	bool operator <(const Node &a)const{
		if(x!=a.x)return x<a.x;
		return y<a.y;
	}
	bool operator >(const Node &a)const{
		if(x!=a.x)return x>a.x;
		return y>a.y;
	}
}a[N];
bool check(Node &s,Node &mid,Node &t){return (mid.y-s.y)*(t.x-mid.x)<=(t.y-mid.y)*(mid.x-s.x);}
struct convex{
	int top,cnt,l,r;
	Node b[M],st[M];
	void build(){
		top=0;
		for(int i=1;i<=cnt;i++){
			while(top>1&&check(st[top-1],st[top],b[i]))top--;
			st[++top]=b[i];
		}
	}
	void change(int x,Node v){//表示将位于 x 的函数修改为 v
		int now;
		bool flag=0; 
		for(int i=1;i<=cnt;i++){
			if(b[i].id==x){
				flag=1;
				now=i;
				b[i]=v;
				break;
			}
		}
		if(!flag){
			b[++cnt]=v;
			now=cnt;
		}
		while(now<cnt&&b[now]>b[now+1]){
			swap(b[now],b[now+1]);
			now++;
		}
		while(now>1&&b[now]<b[now-1]){
			swap(b[now],b[now-1]);
			now--;
		}
		return build();
	}
	int query(int K){
		if(!top)return -inf;
		int l=1,r=top;
		while(l<r){
			int mid=l+r>>1;
			if(st[mid].y-st[mid+1].y<(st[mid+1].x-st[mid].x)*K)l=mid+1;
			else r=mid;
		}
		return st[l].x*K+st[l].y;
	}
}St[M];
void init(){
	B=sqrt(n)+1;
	tomax(B,min(100ll,n));
	for(int i=1,now;i<=n;i++){
		now=id[i]=(i-1)/B+1;
		if(!L[now])L[now]=i;
		R[now]=i;
	}
}
void query(int k,int l,int r){
	int idL=id[l],idR=id[r],ans=-inf;
	if(idR-idL<=1){
		for(int i=l;i<=r;i++)
			if(a[i].id)
				tomax(ans,a[i].x*k+a[i].y);			
	}else{
		for(int i=R[idL];i>=l;i--)
			if(a[i].id)
				tomax(ans,a[i].x*k+a[i].y);
		for(int i=L[idR];i<=r;i++)
			if(a[i].id)
				tomax(ans,a[i].x*k+a[i].y);
		for(int i=idL+1;i<idR;i++)
			tomax(ans,St[i].query(k));
	}
	if(ans==-inf)puts("nema");
	else write(ans),Nxt;
}
signed main(){
	read(n),read(m);
	init();
	for(int i=1,opt,t,k,s,z,l,r;i<=m;i++){
		read(opt);
		if(opt==1){
			read(t),read(k),read(z),read(s);
			a[k]={z,s-z*t,k};
			St[id[k]].change(k,Node{z,s-z*t,k});
		}else{
			read(t),read(l),read(r);
			if(l>r)swap(l,r);
			query(t,l,r);
		}
	}
}
```
