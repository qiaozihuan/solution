从给定的 $k$ 进行分析。设区间内一种颜色的数量为 $x$，设其总数量为 $sum$，则该颜色需要满足条件，当且仅当：
$$
\max(1,\left\lceil\dfrac{sum-k}{2}\right\rceil
)\le x\le \left\lfloor\dfrac{sum+k}{2}\right\rfloor
$$
设对于颜色 $i$，其要满足条件，区间内颜色数量区间为 $\left[L_i,R_i\right]$。

考虑每种颜色 $i$ 对答案的贡献。由上面的式子可得只有在该区间颜色数量在 $\left[L_i,R_i\right]$ 内的贡献为 $1$，否则为 $0$。

对每个问题进行离线，按区间左端点从小到大排序，那么我们要做的就是将这个数量的区间转化为具体的贡献。

考虑通过差分的方式进行计算。具体的，设 $nxt_i$ 表示下一个与 $i$ 颜色相同的位置。

那么每个颜色的合法区间就能确定了，对于一个询问，通过将该区间往后移到适合的位置 $\left[l,r\right]$，$l$ 对应位置 +1，$r+1$ 对应位置 -1 即可。用树状数组维护。

```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read(){
    int res=0;
	char ch=getchar();
	while(ch<'0'||ch>'9')ch=getchar();
    while(ch<='9'&&ch>='0')res=res*10+(ch^48),ch=getchar();
	return res;
}
int n,m,k,a[1000010],cnt[1000010],lst[1000010],nxt[1000010];
int L[1000010],R[1000010],pl[1000010],pr[1000010],vis[1000010];
int tree[1000010],ans[1000010];
int lowbit(int x){return x&(-x);}
void add(int x,int y){
	while(x<=n+1){
		tree[x]+=y;
		x+=lowbit(x);
	}
}
int sum(int x){
	int res=0;
	while(x>0){
		res+=tree[x];
		x-=lowbit(x);
	}
	return res;
}
struct node{
	int l,r,id;
}q[1000010];
bool cmp(node x,node y){return x.l<y.l;}
int main(){
	n=read(),m=read(),k=read();
	for(int i=1;i<=n;i++){
		a[i]=read(),cnt[a[i]]++;
		if(lst[a[i]]>0)nxt[lst[a[i]]]=i;
		lst[a[i]]=i;
	}
	for(int i=1;i<=n;i++){
		if(!nxt[i])nxt[i]=n+1;
		if(L[a[i]]>0)continue;
		L[a[i]]=max((int)1,(cnt[a[i]]-k+1)/2);
		R[a[i]]=(cnt[a[i]]+k)/2;
	}
	nxt[n+1]=n+1;
	for(int i=1;i<=m;i++)q[i].l=read(),q[i].r=read(),q[i].id=i;
	sort(q+1,q+m+1,cmp);
	for(int i=1;i<=n;i++){
		int res=1;
		if(vis[a[i]])continue;
		vis[a[i]]=1,pl[a[i]]=i;
		while(res<L[a[i]]&&pl[a[i]]!=n+1)res++,pl[a[i]]=nxt[pl[a[i]]];
		res=1,pr[a[i]]=i;
		while(res<=R[a[i]]&&pr[a[i]]!=n+1)res++,pr[a[i]]=nxt[pr[a[i]]];
		add(pl[a[i]],1),add(pr[a[i]],-1);
	}
	int pos=1;
	for(int i=1;i<=m;i++){
		while(pos<q[i].l){
			add(pl[a[pos]],-1),add(pr[a[pos]],1);
			pl[a[pos]]=nxt[pl[a[pos]]],pr[a[pos]]=nxt[pr[a[pos]]];
			add(pl[a[pos]],1),add(pr[a[pos]],-1),pos++;
		}
		ans[q[i].id]=sum(q[i].r);
	}
	for(int i=1;i<=m;i++)printf("%d\n",ans[i]);
	return 0;
}
```
