弱智吧入吧检测题，我和 std 和某位集训队大神均成功入吧。

先介绍下我的做法：设 $a_i$ 表示公主 $i$ 的 $t$，$b_i$ 表示骑士 $i$ 的 $t$，容易发现对于公主 $i$，只有满足 $a_i\ge b_j$ 的骑士 $j$ 才会影响她的等待时间，因此我们将所有操作按 $t$ 排序，在计算公主 $i$ 的答案前添加相应骑士 $j$。对于骑士 $i$，由线段树分治的思想可知，他只会影响一段区间的公主，具体来说，对于这段区间的公主的答案 $ans_{[l,r]}$，先将它们对 $b_i$ 取 $\max$，再让它们加上 $d$，那么最终公主 $j$ 的答案就是 $\max(ans_j-a_j,0)$。所以需要一个数据结构，支持区间加，区间取 $\max$，单点查询，容易发现这个就是 Segment Tree Beats 的板子，故时间复杂度 $O(n\log n)$。

由于码风冗长，所以[第一种做法的参考代码](https://www.luogu.com.cn/paste/s30i1fel)放剪贴板了。

然后发现上面那个东西不仅要离线还要写 beats 太过于弱智吧了，考虑使用值域线段树在线维护计算公主的答案的过程，你发现每个点可以用两个变量 $ans$ 和 $sum$ 来表示，$ans_{[l,r]}$ 表示 $r$ 时刻到达的公主在只考虑 $[l,r]$ 内的骑士需要等到哪个时刻，$sum_{[l,r]}$ 表示 $[l,r]$ 内的骑士的 $d$ 之和为多少。初始 $ans_{[i,i]}=i$，$sum_{[i,i]}=0$。`+` 和 `-` 操作时对 $ans_{[t,t]}$ 进行单点加减即可。合并左右儿子的过程就是 $ans_{[l,r]}=\max(ans_{[l,mid]}+sum_{[mid+1,r]},ans_{[mid+1,r]})$，$sum_{[l,r]}=sum_{[l,mid]}+sum_{[mid+1,r]}$。最后 $t$ 的答案就是 $ans_{[1,t]}-t$，也即查询前缀。我们在 $O(n\log n)$ 的时间内解决了本题。

第二种做法的参考代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair<int,int> pii;
typedef pair<ll,ll> pll;
#define fi first
#define se second
pll t[4000000];
inline pll merge(const pll &x,const pll &y){return {max(x.fi+y.se,y.fi),x.se+y.se};}
void build(int p,int l,int r){
	t[p].fi=r;
    if(l==r)return;
    int mid=l+r>>1;
    build(p<<1,l,mid),build(p<<1|1,mid+1,r);
}
ll ret;
void query(int p,int l,int r,int k){
    if(r<=k){ret=max(t[p].fi,ret+t[p].se);return;}
    int mid=l+r>>1;
    query(p<<1,l,mid,k);
    if(k>mid)query(p<<1|1,mid+1,r,k);
}
void modify(int p,int l,int r,int k,int v){
    if(l==r){t[p].fi+=v,t[p].se+=v;return;}
    int mid=l+r>>1;
    k<=mid?modify(p<<1,l,mid,k,v):modify(p<<1|1,mid+1,r,k,v);
    t[p]=merge(t[p<<1],t[p<<1|1]);
}
pii a[300000];
int main(){
	int n;
	scanf("%d",&n);
	build(1,0,1e6-1);
	for(int i=0;i<n;++i){
		char op;
		while((op=getchar())!='+'&&op!='-'&&op!='?');
		if(op=='+'){
			scanf("%d%d",&a[i].fi,&a[i].se),--a[i].fi;
			modify(1,0,1e6-1,a[i].fi,a[i].se);
		}
		else if(op=='-'){
			int j;
			scanf("%d",&j),--j;
			modify(1,0,1e6-1,a[j].fi,-a[j].se);
		}
		else{
			int t;
			scanf("%d",&t),--t;
			ret=0;
			query(1,0,1e6-1,t);
			printf("%lld\n",ret-t);
		}
	}
	return 0;
}

```
