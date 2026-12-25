# 思路分析

将操作二 $a_i\gets \max(a_i+c,0)$ 拆开成 $a_i\gets a_i+c$ 和 $a_i\gets \max(a_i,0)$，则题目被转化为维护支持区间加法，区间赋值，区间取 $\max$，查询区间 $0$ 的个数的数据结构。

看到区间 $\max$ 和区间加不难想到 Segment Tree Beats。问题在于我们如何同时维护加法，赋值，取 $\max$ 三个标记。

仔细思考后容易发现，若我们打上赋值标记，可以直接将另外两个标记清空，而加法和取 $\max$ 也可以直接合并到赋值标记上，所以标记的处理我们先对赋值标记进行讨论。若不存在赋值标记，则用维护数域的方法，先下传加法，再下传 $\max$。

- 打赋值标记：

直接将其他标记清空，修改最小值为所赋的值，次小值为正无穷，修改最小值个数为区间长度，同时打上赋值标记。

- 打加法标记：

若存在赋值标记，则直接将赋值标记加上加法标记的值，同时修改最小值。

若不存在，则打上加法标记，同时修改最小值，次小值和取 $\max$ 标记，注意判断后面两个量不存在的情况。

- 打 $\max$ 标记：

若存在赋值标记，则直接令赋值标记取 $\max$，同时修改最小值。

若不存在，则打上 $\max$ 标记，同时修改最小值。

-------------------------------

注意到序列中的数无论何时都非负，所以查询时只要满足当前区间最小值为 $0$，直接返回同时维护的区间最小值个数即可。

其余部分就是 Segment Tree Beats 的基础操作了，时间复杂度为 $O(n\log^2 n)$，运行效率较快，可以通过，注意写的过程中一些初值的赋值。


# Code


```cpp
#include <iostream>
#include <cstdio>
#define int long long
using namespace std;
inline void read(int &a){
	int x=0,f=1;char ch=getchar();
	while(!isdigit(ch)){if(ch=='-')f=-1;ch=getchar();}
	while(isdigit(ch))x=(x<<3)+(x<<1)+ch-48,ch=getchar();
	a=x*f;return;
}
const int N=3e5+10;
const int inf=1e15+7;
int a[N],n,m;
struct node{
	int ad[N<<2],tc[N<<2],len[N<<2],tmx[N<<2];
	int mn[N<<2],mns[N<<2],cn[N<<2];
	#define ls (p<<1)
	#define rs (p<<1|1)
	void push_up(int p){
		if(mn[ls]==mn[rs]){
			mn[p]=mn[ls],cn[p]=cn[ls]+cn[rs];
			mns[p]=min(mns[ls],mns[rs]); 
		}else if(mn[ls]<mn[rs]){
			mn[p]=mn[ls],cn[p]=cn[ls];
			mns[p]=min(mns[ls],mn[rs]);
		}else if(mn[ls]>mn[rs]){
			mn[p]=mn[rs],cn[p]=cn[rs];
			mns[p]=min(mn[ls],mns[rs]);
		}
		return;
	}
	void build(int p,int l,int r){
		tc[p]=tmx[p]=-inf,len[p]=r-l+1;
		if(l==r){
			mn[p]=a[l],mns[p]=inf,cn[p]=1;
			return;
		}else{
			int mid=(l+r)>>1;
			build(ls,l,mid),build(rs,mid+1,r);
			push_up(p);
		}
	}
	void pushadd(int p,int v){
		if(tc[p]!=-inf)tc[p]+=v,mn[p]+=v;
		else{
			ad[p]+=v,mn[p]+=v;
			if(tmx[p]!=-inf)tmx[p]+=v;
			if(mns[p]!=inf)mns[p]+=v;
		}
	}
	void pushcover(int p,int v){
		ad[p]=0;tc[p]=mn[p]=v;tmx[p]=-inf;cn[p]=len[p];mns[p]=inf;
	}
	void pushmax(int p,int v){
		if(tc[p]!=-inf){
			tc[p]=max(tc[p],v);
			mn[p]=max(mn[p],v);
		}else{
			if(mn[p]>=v)return;
			mn[p]=v,tmx[p]=v;
		}
	}
	void push_down(int p){
		if(tc[p]!=-inf){
			pushcover(ls,tc[p]);
			pushcover(rs,tc[p]);
		}else{
			if(ad[p]){
				pushadd(ls,ad[p]);
				pushadd(rs,ad[p]);
			}
			if(tmx[p]!=-inf){
				pushmax(ls,tmx[p]);
				pushmax(rs,tmx[p]);
			}
		}
		tc[p]=tmx[p]=-inf,ad[p]=0;
		return;
	}
	void cover(int p,int l,int r,int L,int R,int c){
		if(L<=l&&r<=R){
			pushcover(p,c);
			return;
		}else{
			int mid=(l+r)>>1;push_down(p);
			if(L<=mid)cover(ls,l,mid,L,R,c);
			if(R>mid)cover(rs,mid+1,r,L,R,c);
			push_up(p);return;
		}
	}
	void add(int p,int l,int r,int L,int R,int v){
		if(L<=l&&r<=R){
			pushadd(p,v);
			return;
		}else{
			int mid=(l+r)>>1;push_down(p);
			if(L<=mid)add(ls,l,mid,L,R,v);
			if(R>mid)add(rs,mid+1,r,L,R,v);
			push_up(p);return;
		}
	}
	void updmax(int p,int l,int r,int L,int R,int v){
		if(mn[p]>=v)return;
		if(L<=l&&r<=R&&v<mns[p]){
			pushmax(p,v);
			return;
		}else{
			int mid=(l+r)>>1;push_down(p);
			if(L<=mid)updmax(ls,l,mid,L,R,v);
			if(R>mid)updmax(rs,mid+1,r,L,R,v);
			push_up(p);return;
		}
	}
	int ask(int p,int l,int r,int L,int R){
		if(mn[p]>0)return 0;
		if(L<=l&&r<=R)return cn[p];
		int mid=(l+r)>>1,cnt=0;push_down(p);
		if(L<=mid)cnt+=ask(ls,l,mid,L,R);
		if(R>mid)cnt+=ask(rs,mid+1,r,L,R);
		return cnt;
	}
	
}tr;
signed main(){
	read(n),read(m);
	for(int i=1;i<=n;i++)read(a[i]);
	tr.build(1,1,n);
	while(m--){
		int o,l,r,x;
		read(o),read(l),read(r);
		if(o==1)read(x),tr.cover(1,1,n,l,r,x);
		if(o==2)read(x),tr.add(1,1,n,l,r,x),tr.updmax(1,1,n,l,r,0);
		if(o==3)printf("%lld\n",tr.ask(1,1,n,l,r));  
	}
	return 0;
} 
```

如有错误，请指出。
