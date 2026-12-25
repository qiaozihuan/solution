记 $L=\sum_{i=1}^m|S_i|$，对于分块部分，直接取块长为根号。

当看到对集合内的元素进行加法时，我的第一印象就是[星野爱](https://www.luogu.com.cn/problem/P12461)这个题。对于将一些集合内的元素所在的位置进行操作，考虑把集合的所有元素摊开到一个长度为 $L$ 的大序列 $A$ 上去做，考虑用 $(x,y)$ 表示 $x\in S_y$。

本题的一个特点是区间加法作用的集合下标并不是连续的一段，但是询问是对于 $a$ 的一段连续的区间。既然我们并不关心元素所述集合的先后顺序，可以将所有二元组按照 $x$ 排序，这样操作就转化成，全局对 $y\in \{b_i|l\le i\le r\}$ 的二元组 $(x,y)$ 加 $v$，并查询 $A$ 序列一段连续区间的和。

对 $A$ 进行分块，考虑加对散/整块查询的贡献。

对于加操作对整块查询的影响，维护 $sum_x$ 表示 $x$ 这一块 $a_i$ 之和。容易处理出 $f_{x,i}$ 表示对 $b_{1\sim i}$ 做加操作，块 $x$ 受到几次贡献，这个是容易求的，处理每一块信息之前，用桶存一下然后前缀和即可。这部分可以 $O(k\sqrt{L})$ 预处理，单次操作 $O(\sqrt{L})$，单次查询 $O(\sqrt{L})$。

对于加操作对散块查询的影响，不能像上面一样维护一个前缀对一个位置的贡献了，因为两个部分都变成 $O(n)$ 量级的了，不过可以考虑对序列 $b$ 分块，散块加对散块查询的贡献可以暴力计算，整块加对散块查询的贡献可以仿照上面的思路（其实就是两个维度的量级换了一下）维护每一个块的标记。这部分可以 $O(L\sqrt{k})$ 预处理，单次操作 $O(\sqrt{k})$，单次查询 $O(\sqrt{k})$。

这样，最终时间复杂度就做到了 $O(L\sqrt{k}+k\sqrt{L}+q(\sqrt{k}+\sqrt{L}))$。空间复杂度为 $O(L\sqrt{k}+k\sqrt{L})$。如果你想我一样人傻常数大会被卡空间，直接取块长为 $600$ 应该就行，跑的还挺快的。

::::info[Code]

~~话说只有我注意到了题目名称和背景是 86 吗~~。

代码仅供参考。

```cpp
#include <bits/stdc++.h>
#define mp make_pair
#define pii pair<int,int>
#define fi first
#define se second
using namespace std;
typedef unsigned int u32;
const int N=1e5+10;
const int M=3e5+10;
const int V=(1<<16);
int n,k,m,q,b[N],L,B,S,cnt[N],st[N],ed[N];
u32 f[205][M],g[505][N],w[N],sum[605],tag[605];
pii a[M];
void init(){
	B=600;
	for(int i=1,l,r;(i-1)*B<k;i++){
		l=(i-1)*B+1,r=min(i*B,k);
		for(int j=l;j<=r;j++){
			cnt[b[j]]++;
		}
		for(int j=1;j<=L;j++){
			f[i][j]=f[i][j-1];
			f[i][j]+=cnt[a[j].se];
		}
		for(int j=l;j<=r;j++){
			cnt[b[j]]--;
		}
	}
	S=600;
	for(int i=1,l,r;(i-1)*S<L;i++){
		l=(i-1)*S+1,r=min(i*S,L);
		for(int j=l;j<=r;j++){
			cnt[a[j].se]++;
		}
		for(int j=1;j<=k;j++){
			g[i][j]=g[i][j-1];
			g[i][j]+=cnt[b[j]];
		}
		for(int j=l;j<=r;j++){
			cnt[a[j].se]--;
		}
	}
	return;
}
void update(int l,int r,u32 v){
	for(int i=1;(i-1)*S<L;i++){
		sum[i]+=v*(g[i][r]-g[i][l-1]);
	}
	int bl=(l-1)/B+1,br=(r-1)/B+1;
	if(bl==br){
		for(int i=l;i<=r;i++)w[b[i]]+=v;
	}else{
		for(int i=l;i<=bl*B;i++)w[b[i]]+=v;
		for(int i=(br-1)*B+1;i<=r;i++)w[b[i]]+=v;
		for(int i=bl+1;i<br;i++)tag[i]+=v;
	}
	return;
}
u32 query(int l,int r){
	if(l>r)return 0;
	u32 res=0;int bl=(l-1)/S+1,br=(r-1)/S+1;
	if(bl==br){
		for(int i=l;i<=r;i++)res+=w[a[i].se];
		for(int i=1;(i-1)*B<k;i++){
			res+=tag[i]*(f[i][r]-f[i][l-1]);
		}
	}else{
		res=query(l,bl*S)+query((br-1)*S+1,r);
		for(int i=bl+1;i<br;i++)res+=sum[i];
	}
	return res;
}
int main(){
	scanf("%d %d %d %d",&n,&k,&m,&q);
	for(int i=1;i<=k;i++)scanf("%d",b+i);
	for(int i=1,c;i<=m;i++){
		scanf("%d",&c);
		for(int j=1,x;j<=c;j++){
			scanf("%d",&x);
			a[++L]=mp(x,i);
		}
	}
	sort(a+1,a+1+L);
	st[n+1]=L+1;
	for(int i=1;i<=L;i++){
		if(!st[a[i].fi])st[a[i].fi]=i;
		ed[a[i].fi]=i;
	}
	for(int i=1;i<=n;i++)if(!ed[i])ed[i]=ed[i-1];
	for(int i=n;i>=1;i--)if(!st[i])st[i]=st[i+1];
	init();
	u32 ans=0;
	u32 l,r,x,o;
	while(q--){
		scanf("%u %u %u",&o,&l,&r);
        l^=ans,r^=ans;
		if(o==1){
			scanf("%u",&x);
			update(l,r,x);
		}else{
			l=st[l],r=ed[r];
			ans=query(l,r);
			printf("%u\n",ans);
            ans%=V;
		}
	}
	return 0;
}
```

::::

如有错误，请指出。
