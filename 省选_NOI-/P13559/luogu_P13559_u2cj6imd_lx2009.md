~~这道题竟然没人写题解，那就让蒟蒻来水一篇吧。~~

首先考虑乱搞，比如说先取一个叶子节点，然后隔一个取一个但是我们不知道隔一个后取一个的情况怎样，这样做法是没有确定性的，做题经验告诉我们，我们一定要选择确定性的做法。

操作次数是 $4\lceil\sqrt{n} \rceil$ 的简单做法不再阐述。

那么必然考虑从一个确定的方面入手，考虑最普适的一个方面，没错，从叶子节点入手。

一个朴素的想法是，如果我们能将所有叶子节点依次选出，因为一棵树中的节点最大度数至多是叶子节点的数量，那么直接满足度数的包含条件，但是很可惜，在某些情况下这种策略是不可行的。

如下面的情况：

![sample](https://cdn.luogu.com.cn/upload/image_hosting/bnulzto5.png)

这种情况下，叶子节点有 $8$ 个，但是度数集合的大小只有 $2$。我们如果依次选择叶子节点则很大程度上浪费了。

我们关注 $4\lceil \sqrt{n} \rceil$ 的朴素策略，发现它的优点是可以通过 $2$ 次操作将一个很大的度数搞出来。

考虑两种策略的结合，先从大到下遍历度数集合，如果剩下的操作次数作用在叶子节点上已经足够覆盖当前的最大度数，那么采用依次选择叶子节点的策略，反之采用选一次删一次节点的朴素策略。

容易证明这种操作次数至多是 $2 \lceil \sqrt{n} \rceil$。

**Code:**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define maxn 250001
int n,u,v,m;
int in[maxn];
int p[maxn];
vector<int>d;
set<int,greater<int> >P; 
vector<int>ans;
template<typename T>inline void readT(T &x){
    bool f=1;x=0;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-') f=!f;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}
    x=(f?x:-x);return;
}
template<typename T>
inline void writeT(T x){
    if(x<0) putchar('-'),x=-x;
    if(x>9) writeT(x/10);
    putchar(x%10+'0');return;
}
void solve(){
	d.clear(); P.clear(); ans.clear();
	readT(n); readT(m);
	for(int i=1;i<=n;i++)in[i]=0;
	for(int i=1;i<=n-1;i++)readT(u),readT(v),in[u]++,in[v]++;
	for(int i=1;i<=n;i++)if(in[i]==1)d.push_back(i);
	for(int i=1;i<=n;i++)p[in[i]]=i;
	for(int i=1;i<=n;i++)P.insert(in[i]);
	int rest=m,sz=d.size();	
	for(int x:P){
		int res=min(rest,sz); 
		if(res>=x)break;
		else ans.push_back(p[x]),ans.push_back(p[x]),rest-=2;
	}
	for(int i=0;i<min(rest,sz);i++)ans.push_back(d[i]);
	writeT(ans.size()); printf("\n");
	for(int x:ans)writeT(x),printf(" ");
	printf("\n");
	return;
}
int main(){
	int T; readT(T);
	while(T--)solve(); 
	return 0;
}
```

卡了卡常，目前是你谷最优解？

[提交记录](https://www.luogu.com.cn/record/243429840)
