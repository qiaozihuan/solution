模拟赛上遇到类似题，这里来补一发。题解区以树剖做法为主，还有少量平衡树启发式合并，这里我提供一种好懂的线段树合并做法。

这一题也作为自己的线段树合并学习笔记，因此会写的比较详细。


## 题目大意
经过显然的贪心思想转化后，我们得到形式化题意：

给一棵树，每个点有点权，设一个以 $i$ 为根的子树内所有点的点权从小到大排序是 $a_1,a_2,\cdots,a_{siz_i}$，则点 $i$ 的权值为：
$$f_i=\sum_{i=1}^{siz_i} i\times a_i$$

输出 $\sum_{i=1}^nf_i$。

## 解题思路
考虑对每一个节点，在值域 $[1,10^8]$ 上开一棵动态开点权值线段树。

**思考 1**：这个权值线段树中，每个节点我们要记录什么信息？

分别为：

0. 可以记录区间左右端点 $\red {l,r}$，也可以不记录，如果你在递归过程中存储 $l,r$  就不用了;
1. 左儿子，右儿子的编号 $\red {lson,rson}$；
2. 这个区间所代表的权值 $\red {sum}$，即：设这个区间中，存在值分别为 $b_1,b_2,b_3,\cdots,b_{sz}(l\le b_1\le b_2\le b_3\le \cdots \le b_{sz}\le r)$ 的元素，那么 $sum=\sum_{i=1}^{sz} i\times b_i$;
3. 为了 `pushup`，我们还要记录区间中存在值的个数 $\red{cnt}$，即 $2$ 中所设的 $sz$;
4. 为了 `pushup`，我们还要记录区间中所有值的和 $\red s$，即 $2$ 中所设的 $\sum_{i=1}^{sz}b_i$。

****

**思考 2**：我们如何在动态开点线段树中 `pushup`？

首先， $s$ 和 $cnt$ 都非常好转移，直接相加即可。

$s[i]=s[lson]+s[rson].$

$cnt[i]=cnt[lson]+cnt[rson].$

其次我们考虑 $sum$ 应该如何转移。

我们是一个权值线段树，天然的就有左儿子区间中的所有数，小于右儿子区间中的所有数。因此就天然满足了上面**有序**的性质。

根据上文所说，我们要把较大的数放在后面，较小的数放在前面。右子树中的所有数，都向右平移了 $cnt[lson]$ 个单位。

例如左子树中的元素为 $1,3,4$，右子树中的是 $5,8$。那么排序之后，$1,3,4$ 的位置不变，仍然是第一个，第二个和第三个，但是 $5,8$ 的位置都增加了 $cnt[lson]=3$。

因此我们可以得到：

$sum[i]=sum[lson]+sum[rson]+s[rson]\times cnt[lson].$

****

**思考 3**：直接每个点开一棵动态开点权值线段树，空间、时间复杂度是什么？

直接开，时空复杂度都会飙升到 $O(n^2\log n)$ 的级别。因此我们需要考虑使用更高级的数据结构思想来优化这个算法过程。

****

### 线段树合并

对于两棵动态开点线段树 $T_1,T_2$，我们可以把对应位置进行合并，得到一棵新线段树 $T$。

其具体算法过程为：
1. 如果 $T_1,T_2$ 对应位置均为空，那么合并起来的 $T$ 的这个位置也为空；
2. 如果 $T_1,T_2$ 对应位置只有一个有节点，那么合并起来的节点就是这个节点；
3. 如果 $T_1,T_2$ 对应位置都存在节点：
	- 该位置为叶子节点，即区间的 $l=r$，那么直接合并。
   - 该位置为非叶节点，那么分别合并他的左右儿子节点，然后再 `pushup`。

可以证明其时间复杂度为增加的节点总数，即 $O(n\log n)$。


**思考 4**：本题为什么能够使用线段树合并？

因为树这个结构，就存在着合并关系。树中节点 $u$ 的各个子节点的线段树进行合并，然后再并上 $u$ 本身的信息，就成为了 $u$ 这棵线段树的信息。

****
**思考 5**：在本题的线段树合并中，叶子节点如何进行合并？

叶子节点就是 $l=r$ 的节点，即此处的元素值都相等。因此我们可以把 $cnt$ 数组和 $s$ 数组简单的相加，然后根据等差数列求和，$sum=\dfrac{cnt\times(cnt-1)\times l}{2}$。

经过上述思考过程，本题就解决完毕了。我们只需要把所有节点的线段树中的 $sum[root]$ 简单相加即可得到答案。


## 注意点
1. 注意空间限制，最好不要记录 $l,r$，而改成递归中的参数。还有不要乱开 `long long`，该取模的地方乘上 `1ll` 即可。
2. $sum[root]$ 要时时刻刻记录，因为这个信息可能会被覆盖掉。

### 参考代码
我这里使用了结构体存储线段树中的信息。

闲话：一开始全开了 `ll`，后来发现 MLE 了，就直接 `typedef int ll`，很抽象。


```cpp
#include<bits/stdc++.h>
#define maxn 500010
#define maxm 1000010
using namespace std;
typedef int ll;
const ll mod =1e9+7;
int tt,n,x,y,a[maxn],kk,poi[maxn],v[maxm],nex[maxm];
int cnt,root[maxn];
int ans[maxn],ansans;
struct node{
	int lson,rson;
	int cnt,sum,s;
}t[maxn*30];
void add_edge(ll x,ll y){
	kk++;v[kk]=y;nex[kk]=poi[x];poi[x]=kk;
}
void pushup(ll i){
	t[i].s=(t[t[i].lson].s+t[t[i].rson].s)%mod;
	t[i].cnt=(t[t[i].lson].cnt+t[t[i].rson].cnt)%mod;
	t[i].sum=(1ll*t[t[i].rson].s*t[t[i].lson].cnt%mod+t[t[i].rson].sum+t[t[i].lson].sum)%mod;
}
ll xiugai(ll i,ll l,ll r,ll k){
	ll save=i;
	if(i==0)save=++cnt;
	if(l==r){
		t[save].cnt++;
		t[save].s=(t[save].s+k)%mod;
		t[save].sum=(1ll*(t[save].cnt+1)*t[save].cnt/2*k)%mod;
		return save;
	}
	ll mid=(l+r)>>1;
	if(k<=mid)t[save].lson=xiugai(t[save].lson,l,mid,k);
	else t[save].rson=xiugai(t[save].rson,mid+1,r,k);
	pushup(save);
	return save;
}
ll merge(ll x,ll y,ll l,ll r){
	if(!x||!y)return x+y;
	if(l==r){
		//that's a leaf,and we should merge them?
		t[x].s=(t[x].s+t[y].s)%mod;
		t[x].cnt=(t[x].cnt+t[y].cnt)%mod;
		t[x].sum=(1ll*(t[x].cnt+1)*t[x].cnt/2*l)%mod;
		return x;
	}
	ll mid=(l+r)>>1;
	t[x].lson=merge(t[x].lson,t[y].lson,l,mid);
	t[x].rson=merge(t[x].rson,t[y].rson,mid+1,r);
	pushup(x);
	return x;
}
void dfs(ll x,ll fa){
	ll save=poi[x];
	while(save>0){
		if(v[save]!=fa){
			dfs(v[save],x);
			root[x]=merge(root[x],root[v[save]],1,1e8);
		}
		save=nex[save];
	}
	root[x]=xiugai(root[x],1,1e8,a[x]);
	ans[x]=t[root[x]].sum;
}
void solve(){
	cin>>n;	
	for(int i=1;i<n;i++){
		cin>>x>>y;
		add_edge(x,y);add_edge(y,x);
	}
	for(int i=1;i<=n;i++)cin>>a[i];
	
	dfs(1,0);
	for(int i=1;i<=n;i++)
		ansans=(ansans+ans[i])%mod;
	cout<<ansans<<endl;
	
}
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	tt=1;
	while(tt--)solve();
	return 0;
}
```
