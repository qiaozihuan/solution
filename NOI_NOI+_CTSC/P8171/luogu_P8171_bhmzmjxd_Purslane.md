# Solution

**注意：这篇题解的 $a$ 指的似乎都是区间中某个数的出现次数，并非序列本身，如果引起了困扰非常抱歉。**

马上要省选了兄弟们，所以这篇题解着重讲解如何把这个题秒了，关键结论就不给证明了哦哦。

本题有点古早 CNOI 的感觉，来点公式化做题。

第一步，**尝试给出一个多项式时间复杂度的暴力**。在我刚开始学 OI 的时候（上高中之前），我始终打不出什么比较好的成绩，因为对于难题我只会写指数复杂度的爆搜。这道题的暴力，暴力应当就是处理单组询问，可以使用一大堆循环。现在我们只需要处理一个简单的最优化问题。

第二步，**对最优结构进行调整，得到最优解的必要条件**。相同的数一定会排在一块（使用调整法，记录将不连续但权值相同的数放在一起的增量），所以每个数的参量只有其出现次数。也就是给定序列 $a$，需要求 $\sum_{i=1}^m \sum_{j=i+1}^m (j-i+1)a_ja_i$ 的最小值（内部会有 $\displaystyle\sum_{i=1}^m \dfrac{a_i(a_i+1)}{2}$ 的贡献，但是显然是常量）。

直接调整可以发现 $a$ 一定是单峰的。这时候使用不要脸的打表手段得到，必定是最大值在最中间，然后从大到小往两侧交替加数。（证明略，据说很复杂）

这样最优结构是唯一确定的了，因此这道题就变为计算题而不是最优化题了。

第三步，**弄明白在给定最优解的情况下，如何计算答案**。

考虑记录 $pre_i$ 为 $\sum_{j=1}^i a_j$，$sum_i = \sum_{j=1}^i (i-j+1) a_j$。

这样有 $pre_i = pre_{i-1} + a_i$，$sum_i = sum_{i-1} + pre_i$。

则答案就是 

$$\sum_{i=1}^m \dfrac{a_i(a_i+1)}{2} + \sum_{i=1}^m a_i (pre_{i-1}+sum_{i-1})$$

因此得到了 $O(m)$ 的计算方法。

第四步，**分析问题性质，分析第三步如何加速，并且套用一些经典技巧对整体进行优化**。

显然有 $\sum_{i=1}^m a_i = len$，所以 $a_i$ 的取值只有 $O(\sqrt {len})$ 种。

所以排序之后的 $a_i$，按照相同值合并之后也只有 $O(\sqrt n)$ 个连续段。

而同一个连续段内，$sum$ 和 $pre$ 的变化都是很有规律的。随便写几项就可以发现（设有长度为 $k$ 个 $u$）：

$$
ans' \leftarrow ans + k \dfrac{u(u+1)}{2} + \left(sum \times k + \dfrac{k(k+1)}{2} \times pre + u \sum_{i=1}^k \dfrac{(i-1)(i+2)}{2} \right) \\
pre' \leftarrow pre + u \times k \\
sum' \leftarrow sum + k\times pre + \dfrac{k(k+1)}{2} u
$$

稍微预处理一下就是 $O(\sqrt n)$ 单次的了。

剩下的问题是，怎么把所有的 $a$ 找到。这种问题往往能用莫队解决。

那么我们需要再区间数颜色这种问题的基础上，统计处颜色的数量的所有可能值。考虑建立一个双向链表，记录所有可能的 $a$ 的前驱和后继。

> UPD：这里可能有歧义。我的意思是，动态维护当前序列的桶记作 $a$，然后再维护 $a$ 的桶，找到这个桶中所有非 $0$ 的数。

这样本题就可以在 $O(q \sqrt n)$ 的复杂度内完成了。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=3e5+10;
int n,q,a[MAXN],ppre[MAXN],cnt[MAXN],cc[MAXN],pid[MAXN],nid[MAXN];
void add_node(int u,int pp,int nn) {
	return nid[pp]=u,pid[nn]=u,nid[u]=nn,pid[u]=pp,void();	
}
void del_node(int u) {int pp=pid[u],nn=nid[u];nid[pp]=nn,pid[nn]=pp,pid[u]=nid[u]=0;return ;}
void add(int u) {
	if(cc[cnt[u]+1]==0) add_node(cnt[u]+1,cnt[u],nid[cnt[u]]);
	if(cc[cnt[u]]==1) del_node(cnt[u]);
	cc[cnt[u]]--,cnt[u]++,cc[cnt[u]]++;
	return ;
}
void del(int u) {
	if(cc[cnt[u]-1]==0) add_node(cnt[u]-1,pid[cnt[u]],cnt[u]);
	if(cc[cnt[u]]==1) del_node(cnt[u]);
	cc[cnt[u]]--,cnt[u]--,cc[cnt[u]]++;
	return ;
}
int calc(void) {
	deque<pair<int,int>> dq;
	int u=pid[300000+1],flg=0;
	while(u!=0) {
		if(flg) dq.push_back({u,cc[u]-cc[u]/2}),dq.push_front({u,cc[u]/2});
		else dq.push_front({u,cc[u]-cc[u]/2}),dq.push_back({u,cc[u]/2});
		flg^=(cc[u]&1),u=pid[u];
	}
	int ans=0,pre=0,sum=0;
	while(!dq.empty()) {
		auto pr=dq.front(); dq.pop_front();
		int u=pr.first,k=pr.second;	
		ans+=k*u*(u+1)/2+u*(pre*k+k*(k+1)/2*sum+u*ppre[k]),pre=pre+k*sum+k*(k+1)/2*u,sum=sum+k*u;
	}
	return ans;
}
struct INFO {int l,r,id;}qr[MAXN];
bool operator <(INFO A,INFO B) {
	if(A.l/1300!=B.l/1300) return A.l/1300<B.l/1300;
	return A.r<B.r;	
}
int l=1,r=0,ans[MAXN];
void mo(void) {
	ffor(i,1,q) {
		while(r<qr[i].r) add(a[++r]);
		while(l>qr[i].l) add(a[--l]);
		while(r>qr[i].r) del(a[r--]);
		while(l<qr[i].l) del(a[l++]);
		ans[qr[i].id]=calc();
	}
	return ;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>q;
	ffor(i,1,n) cin>>a[i];
	ffor(i,1,n) ppre[i]=ppre[i-1]+(i-1)*(i+2)/2;
	ffor(i,1,q) cin>>qr[i].l>>qr[i].r,qr[i].id=i;
	sort(qr+1,qr+q+1);
	pid[300000+1]=0,nid[0]=300000+1,cc[0]=cc[300000+1]=1000000000;
	mo();
	ffor(i,1,q) cout<<ans[i]<<'\n';
	return 0;
}
```
