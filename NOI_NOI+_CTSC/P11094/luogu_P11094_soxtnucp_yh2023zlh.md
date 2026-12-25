写代码前一定要搞好思路啊，不然边写边调搞一天。

---

刚看到题，发现直接用栈维护是 $O(n^2)$ 的，还难以优化，于是考虑推性质。

有一个显然的贪心策略：**当断即断**！意思是能有可以砍的树一定砍。于是只要操作合法，砍到不能再砍时一定最优。

如果我们想砍倒一颗树，就要考虑其左或右的连锁反应。拿左举例，区间 $(x_i-h_i,x_i)$ 内的树木必须全部砍倒，于是能向右砍的向右砍，不能向右的向左砍（会碰到 $i$ ）。但是这些树木中又有需要向左的树木，这是子问题，于是用递推求解。

抽象出来，就是求满足：

- $x_j+h_j>x_i$
- $x_j>x_i-h_i$

的所有 $j$ 的 $dp_j$ 的最小值（$dp_i$ 代表砍倒 $i$ 需要砍倒 $[dp_i,i-1]$）,注意到这是二元式子，用树套树是双 log，不可行，再推性质：

- 都满足条件二的情况下，满足条件一的 $j$ 会比其右侧的不满足的更优。

如何证？令 $j$ 满足而 $k$ 不满足，有 $h_k≤x_i-x_k<x_i-x_j<h_j$，又 $x_j-h_j<x_k-h_j<x_k-h_k$，而  $dp_j$ 的大小由 $x_j-h_j$ 决定（其向后延伸的长度），于是证毕。

建议画成图看：
![](https://cdn.luogu.com.cn/upload/image_hosting/uojkezpt.png)
有了这个，就可以忽略第一个条件，直接求满足两条件的最后一个下标，求其与 $i-1$ 之间的 $dp$ 的最小值即可。

记第一次的 $dp_i$ 为 $L_i$，然后把这个对着右边也用一次，记做 $R_i$，题目所求即为：$l≤i≤r,l≤L_i,R_i≤r$ 的 $i$ 的数量。

直接求仍不好做，于是把后两个条件单独统计贡献，再减去其交集的贡献即可。

码量很大，建议封装成函数~~而不是像我一样写成一坨~~。

```cpp
#include<bits/stdc++.h>
#define lowbit(x) (x&(-x))
using namespace std;
const int N=5e5+7,inf=1e9+7;
int n,m,q,x[N],h[N],idx,l[N],r[N],ans[N],g[N],mn[N],num;
struct node{
	int l,r,c;
}t[N*2],p[N],f[N];
inline int init(int l,int r){
	int mid=l+r>>1,pos=++idx;
	t[pos].c=-inf;
	if(l==r) return pos;
	t[pos].l=init(l,mid),t[pos].r=init(mid+1,r);
	return pos;
}
inline bool cmp(node x,node y){
	return x.r<y.r;
}
inline bool cmp_(node x,node y){
	return x.l<y.l;
}
inline void up(int pos){
	t[pos].c=max(t[t[pos].l].c,t[t[pos].r].c);
}
inline void add(int l,int r,int k,int x,int pos){
	int mid=l+r>>1;
	if(l==r){t[pos].c=x;return;}
	if(k<=mid) add(l,mid,k,x,t[pos].l);
	else add(mid+1,r,k,x,t[pos].r);
	up(pos);
}
inline int ask(int l,int r,int k,int x,int pos){
	if(!x) return 0;
	int mid=l+r>>1;
	if(l==r) return (t[pos].c>x?l:0);
	if(k<=mid&&t[t[pos].l].c>x){
		int res=ask(l,mid,k,x,t[pos].l);
		if(res||t[t[pos].r].c<=x) return res;
		return ask(mid+1,r,mid+1,x,t[pos].r);
	}
	else return ask(mid+1,r,max(mid+1,k),x,t[pos].r);
}
inline int pre(int pos){
	int l=1,r=pos-1,mid=0,ans=-inf;
	while(l<=r){
		mid=l+r>>1;
		if(x[mid]<=x[pos]-h[pos]) ans=mid,l=mid+1;
		else r=mid-1; 
	}
	return ans+1;
}
inline void add(int k,int x){
	if(k==-inf||k==inf) return;
	num++;
	while(k<=n) g[k]+=x,k+=lowbit(k);
}
inline int ask(int k){
	int res=0;
	while(k) res+=g[k],k-=lowbit(k);
	return res;
}
inline void add_(int k,int x){
	while(k<=n) mn[k]=min(mn[k],x),k+=lowbit(k);
}
inline int ask_(int x,int y,bool op){
	int res=inf;
	while(y>=x){
		if(y-lowbit(y)+1>=x) res=min(res,mn[y]),y-=lowbit(y);
		else res=min(res,(op?r[y]:l[y])),y--;
	}
	return res;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++) cin>>x[i]>>h[i];
	for(int i=1;i<=q;i++) cin>>p[i].l>>p[i].r,p[i].c=i;
	init(1,n);
	for(int i=1;i<=n;i++) mn[i]=inf;
	for(int i=1;i<=n;i++){
		if(x[i]-h[i]<x[1]){
			l[i]=-inf,add(1,n,i,x[i]+h[i],1);
			add_(i,l[i]);continue;
		}
		int cnt=pre(i),tmp=ask(1,n,cnt,x[i],1);
		if(!tmp) l[i]=cnt;
		else l[i]=min(ask_(tmp,i-1,0),cnt);
		add(1,n,i,x[i]+h[i],1),add_(i,l[i]);
	}
	idx=0,init(1,n),reverse(h+1,h+n+1);
	reverse(x+1,x+n+1);
	for(int i=1;i<=n;i++) x[i]=-x[i];
	for(int i=1;i<=n;i++) mn[i]=inf;
	for(int i=1;i<=n;i++){
		if(x[i]-h[i]<x[1]){
			r[i]=-inf,add(1,n,i,x[i]+h[i],1);
			add_(i,r[i]);continue;
		}
		int cnt=pre(i),tmp=ask(1,n,cnt,x[i],1);
		if(!tmp) r[i]=cnt;
		else r[i]=min(ask_(tmp,i-1,1),cnt);
		add(1,n,i,x[i]+h[i],1),add_(i,r[i]);
	}
	reverse(r+1,r+n+1); 
	for(int i=1;i<=n;i++) r[i]=n+1-r[i];
	sort(p+1,p+q+1,cmp_);
	idx=q;
	for(int i=n;i>=1;i--){
		add(r[i],1);
		while(p[idx].l==i){
			ans[p[idx].c]+=ask(p[idx].r);
			idx--;
		}
	}
	for(int i=1;i<=n;i++) g[i]=0;
	idx=1,num=0,sort(p+1,p+q+1,cmp);
	for(int i=1;i<=n;i++){
		add(l[i],1),f[i]=(node){l[i],r[i],i};
		while(p[idx].r==i){
			ans[p[idx].c]+=num-ask(p[idx].l-1);
			idx++;
		}
	}
	sort(f+1,f+n+1,cmp);
	for(int i=1;i<=n;i++) g[i]=0;
	idx=1,num=0;
	for(int i=1;i<=n;i++){
		while(p[idx].r<f[i].r&&idx<=q){
			ans[p[idx].c]-=num-ask(p[idx].l-1);
			idx++;
		}
		add(f[i].l,1);
	}
	while(idx<=q){
		ans[p[idx].c]-=n-ask(p[idx].l-1);
		idx++;
	}
	for(int i=1;i<=q;i++) cout<<ans[i]<<'\n';
	return 0;
} 
```
竟然是最优解 rk12。
