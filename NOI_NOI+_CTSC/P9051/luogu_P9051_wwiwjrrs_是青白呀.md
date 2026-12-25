首先，我们显然有一个 $O(n)$ 求固定序列最大子段和的方案。于是可以二分答案 $x$，check 的部分套上一个 dp 解决：设 $dp_{i,j}$ 表示考虑到 $i$，从 $b$ 中选了 $j$ 个数，目前的最大子段和不超过 $x$ 的最大后缀和的最小值。转移有 $dp_{i,j}=\max(\min(dp_{i-1,j}+a_i,dp_{i-1,j-1}+b_i),0)$。

这个 dp 状态数爆炸了，贪心对最大字段和问题显然没有出路，考虑**整体 dp 优化**。将 $(j,dp_{i,j})$ 作为点刻画在平面直角坐标系上，第一个转移是整体抬升 $a_i$ 的高度，但第二个转移，由于我们不知道点之间的大小关系，是不好实现的。同时，最后抬平到 $0$ 和抹掉大于 $x$ 的操作也不好做。

于是考虑找一个办法让点变得有序，这样抬平和抹除操作就会好实现一些。若想使得点单调递增，那么就需要满足一个单调性：每多选一个 $b$，花费就增加一点。

此时可以先考虑一个没有 $k$ 的限制的最优状态，假设有 $v$ 个 $i$ 满足 $a_i\leq b_i$，则这 $v$ 个位置选 $a$ 更优，其它的位置选 $b$ 更优。不妨设 $v\geq k$，对于 $v<k$ 的情况可以通过交换 $a$ 和 $b$，且令 $k\gets n-k$ 达成。那么此时，在原本选 $b$ 的位置不变的情况下，还需要选择 $v-k$ 个 $a_i\leq b_i$ 的点选成 $b$，而这样的点越多，显然越劣。

为了方便刻画整个问题，我们交换 $a_i>b_i$ 的 $a_i$ 和 $b_i$，并钦定该位置只能选 $a_i$，同时给 $k\gets k+1$。显然这样处理不会改变答案。此时满足 $b$ 选得越多，答案越劣。最终目标变为对新的 $a$、$b$ 序列，从 $b$ 中选 $n-k$ 个，最小化最大后缀和。你会发现此时 $(j,dp_{i,j})$ 形成了一个下凸壳。

考虑当前情况下的维护方式。我们考虑在 set 中维护每个点相对于前一个点的斜率，这个斜率显然是不降的。同时，我们在外部维护初始点的点值和总的抬升高度。考虑每个操作如何实现：

- 对于全局抬升 $a_i$ 的第一个更新，我们直接修改初始点的点值即可。复杂度 $O(1)$。
- 对于第二个更新，实际上是增加了一个 $b$ 的选择，所有含有贡献大于 $b_i-a_i$ 的 $j$ 都会更新决策，扔掉一个贡献最大的，并选上 $b_i-a_i$，反映在图像中就是插入了一段斜率为 $b_i-a_i$ 的线段，将这个斜率直接插入 set，并更新抬升高度即可。复杂度 $O(\log n)$。
- 对于对 $0$ 取 $\max$ 的操作，实际上是取出所有值小于 $0$ 的点，修改成 $0$，并调整下一个点对应的斜率。可以考虑每次暴力取出最靠前的线段，并更新初始点值和抬升高度，直到初始点值不小于 $0$ 即可。你发现一个线段改为 $0$ 之后，所有的更新都和维护的起始点同步了，于是直接把它取出来单独维护**值位于起始点位置**的个数即可。你发现这样操作的话，一个线段只会被取出来一次，故复杂度均摊到每一次操作是 $O(\log n)$。
- 对于抹去值大于 $x$ 的点的操作，每次暴力取出最靠后的线段，并更新初始点值和抬升高度，直到初始点值加上抬升高度的值不超过 $x$ 即可。复杂度仍然是均摊 $O(\log n)$。

最终只需要判断 set 中所有点数和是否不小于 $n-k+1$ 即可。总复杂度 $O(n\log V\log n)$。

最后构造方案是容易的。我们发现每一个点的斜率都是由一个 $b_i-a_i$ 贡献的。我们找到最后 set 中及外部单独维护的前 $n-k$ 个点，它们对应的 $n-k$ 个 $i$ 就是选成 $b$ 的 $n-k$ 个位置。

代码比较好写。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define ls(x) lson[x]
#define rs(x) rson[x]
#define mp make_pair
#define sec second
#define fir first
#define pii pair<int,int>
#define lowbit(i) i&-i
#define int long long
#define qingbai 666
using namespace std;
typedef long long ll;
const int N=1e5+5,M=105,inf=1e18+7,mo=1e9+7;
void read(int &p){
	int x=0,w=1;
	char ch=0;
	while(!isdigit(ch)){
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(isdigit(ch)){
		x=(x<<1)+(x<<3)+ch-'0';
		ch=getchar();
	}
	p=x*w;
}
int n,k;
int a[N],b[N];
vector<int>posb,posn;
void addz(int pos){
	posn.push_back(pos);
}
struct slope{
	set<pii>s;
	set<pii>::iterator it;
	int stp=0,ht=0;
	void init(){
		stp=0,ht=0;
		s.clear();
	}
	void insert(int del,int x){
		s.insert(mp(del,x)),ht+=del;
	}
	void del_front(){
		while(!s.empty()&&stp+(s.begin()->fir)<0){
			int ndel=s.begin()->fir;
			addz(s.begin()->sec);
			stp+=ndel,ht-=ndel;
			s.erase(s.begin());
		}
		if(!s.empty()&&stp<0){
			int ndel=s.begin()->fir,nid=s.begin()->sec;
			s.erase(s.begin());
			ndel+=stp,ht+=stp,stp=0;
			s.insert(mp(ndel,nid));
		}
		else if(stp<0)stp=0;
	}
	void del_back(int x){
		while(!s.empty()&&stp+ht>x){
			ht-=s.rbegin()->fir;
			it=s.end(),it--;
			s.erase(it);
		}
	}
}S;
bool fix[N];
bool sit[N];
bool check(int x){
	S.init();
	rep(i,1,n){
		S.stp+=a[i];
		if(!fix[i])S.insert(b[i]-a[i],i);
		S.del_front(),S.del_back(x);
		if(S.stp>x)return 0;
	}
	while(!S.s.empty())
	    addz(S.s.begin()->sec),S.s.erase(S.s.begin());
	return (int)posn.size()>=n-k;
}
signed main(){
	read(n),read(k);
	rep(i,1,n)
	    read(a[i]);
	rep(i,1,n)
	    read(b[i]);
	int cntk=0;
	rep(i,1,n)
	    if(a[i]<=b[i])cntk++;
    bool swp=0;
	if(cntk<k){
		swp=1;
		rep(i,1,n)
		    swap(a[i],b[i]);
		k=n-k;
	}
	rep(i,1,n)
	    if(a[i]>b[i])a[i]=b[i],fix[i]=1,k++;
	int le=0,ri=inf,ans=inf;
	while(le<=ri){
		int mid=(le+ri)>>1;
		if(check(mid)){
			posb.clear();
			rep(j,0,n-k-1)
			    posb.push_back(posn[j]);
			ans=mid,ri=mid-1;
		}
		else le=mid+1;
		posn.clear();
	}
	for(auto j:posb)
	    sit[j]=1;
	printf("%lld\n",ans);
	rep(i,1,n){
		if(swp^(sit[i]|fix[i]))printf("B");
		else printf("A");
	}
	return 0;
}
```
