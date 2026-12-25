VP 赛，场切了。耗时 3.5h 硬瞪瞪出来的，场上被过穿了。

就感觉难度其实是不小的，主要是被放在了 T1，所以成为了减速带。由于它，我没调出来 T3。它在比赛中的战术意义感觉是远高于其本身的算法意义的。

但是切都切了，还是水一篇题解纪念一下第个位数次场紫吧。

## 思路

题面强调 $(n+1)/2$ 未必是整数，那么我们分奇偶讨论。

当 $n$ 是偶数时，如果你某种颜色往两边放的数量不同，那么由于你只能放整点，所以是没法填平小数部分的。因此你在两边放的数量一定相等。

显然此时如果某种颜色的个数是奇数一定无解，没办法均分。然后就全是偶数了，直接成对地对称放就可以了。

当 $n$ 是奇数时，你发现对于数量是偶数的颜色也可以对称地放，而对于数量是奇数的颜色可以先拿走其中奇数个构造，然后剩下的部分按偶数构造就行。

你要拿走奇数个元素，那这个奇数到底是多少？

什么情况下能拿 $1$？当且仅当它被放在了中心吧？所以如果只能放一次 $1$。如果原数量只有 $1$ 的颜色数超过了一个也一定是无解的。而且放也是优先放只有 $1$ 个元素的颜色，如果没有这样的颜色才会去放其它奇数颜色。

中点必须要放一个，那没有任何数量为奇数的颜色怎么办？

显然是不可能出现这样的情形的，因为如果你数量全是偶数，那 $n$ 就也是偶数了。

那考虑啥时候可以放 $3$。先将每个位置看作是 $mid+x$ 或 $mid-x$，某种颜色要满足条件即需满足 $\sum x=0$。相当于是从 $[-n/2,n/2]$ 中找出没用过且和为 $0$ 的三个数，那感觉其实是比较容易凑出来的。因此我们先假定一定是先放三个数。

这时我们不禁要问，何时无解？

尝试找出一些比较极限的情况，看看能不能手玩出来。就不妨先假定我们能放满，然后来玩一玩。

```
1
13 5
1 1 1 2 2 2 3 3 3 4 4 4 5
```

这组数据的含义是，我现在有 $13$ 个位置，要放 $5$ 种颜色，除去放在中间的那一个，其余每种颜色都是恰好 $3$ 个元素。

读者先自行尝试构造，再阅读下文。

很出人意料，它是可以被构造的，而且还有很多种方案，我们挑选其中可推广性最强的一种来研究。

```
1 2 3 4 3 4 5 1 2 2 4 1 3
```

乍一看比较难以理解，但我们先去吃一顿饭，然后再持续盯着它看，提升它对我们的好感度。

作为恋爱废物，我需要用 0.5h 才能拉满好感度。相信读者在刚刚浏览的过程中就应该已经看出了规律，没有看出也没关系，笔者会展示攻略。

首先在序列最左边放一个 $1$，然后在右半边最左边也放一个 $1$，这时为了维持平衡，必须要在右半边的倒数第二个位置也放一个 $1$，序列变为：

```
1 0 0 0 0 0 5 1 0 0 0 1 0
```

然后我们在 $1$ 的下一个位置放上一个 $2$。同理，对于右半边，我们将靠左的 $2$ 往右挪一格，那么靠右的 $2$ 就需要往左挪两格，于是序列又变成：

```
1 2 0 0 0 0 5 1 2 2 0 1 0
```

此时我们发现不能再按照前面的方法接着放了，左右指针碰上了。于是我们考虑去右半边填数，此时的右半边有着很好的性质，即一定是 $01$ 交替的。

于是我们在最右边先填一个 $3$，然后在左半边最靠左的位置填一个 $3$，剩下一个 $3$ 的位置随之确定。

```
1 2 3 0 3 0 5 1 2 2 0 1 3
```

最后三个空正好填 $4$。事实上，右边的 $4$ 从 $3$ 的位置挪了两格之后，正好是可以让左边的 $3$ 都往右移一格进空位的，那么我们就成功填满了 $n=13$ 的情形。

然后我们需要将这个做法进行推广，首先不是所有的数据都需要全填 $3$ 个填满，于是我们把所有需要填 $3$ 个的颜色单独拎出来，特地找一个以中点为中心的邻域去填它们，剩下的偶数颜色对称填。

至于单侧长度不为 $6$ 的情况，说实话我也没想清楚，我场上就随便搞了搞，瞎做了一通，仅是确保能过 $n=13$ 填满和样例的。然后交了一发就直接过了，看来数据估计也是挺水的。

赛后 Solwek 向我们证明了这一点。

当然，不是如何推广，而是数据很水。

他的做法是没法构造放 $3$ 放满的情况的，但是他发现这个做法是只会 WA $n\le 15$ 的部分的，因此他直接对其中能填满的情况打表然后就通过了？

？？？？？？？？？？？？？？？？？

## 做法

按照我说的稍微乱做一下就行了。

时间复杂度：$O(T\times(n+k))$

## 代码

```cpp
#include<bits/stdc++.h>
#define PII pair<int,int>
#define DB double
#define LL long long
#define comp complex<double>
#define int long long
//#define int __int128
//const int mod=1e9+7;
//const int mod=998244353;
const LL inf=0x3f3f3f3f,INF=0x3f3f3f3f3f3f3f3f,Inf=0x66ccff66ccff;
const DB pi=acos(-1);
namespace FastIO{
	inline int read(int mod=0){
		int x=0,f=1;char ch=getchar();
		if(mod==0){while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}while(ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}}
		else{while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}while(ch>='0'&&ch<='9'){x=(x*10%mod+ch-48)%mod;ch=getchar();}}
		return x*f;}
	#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
	char buf[1<<23],*p1=buf,*p2=buf,obuf[1<<23],*O=obuf;
	inline int rd(){
		int x=0,f=1;char ch=getchar();
		while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}while(ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
		return x*f;
	}//8(:D
}
using namespace FastIO;
using namespace std;
bool b[200005];
int cnt[200005],ans[200005];
vector<int>vec;
signed main(){
	int t=read(0);
	while(t--){
		bool fl=1;
		int n=read(0),m=read(0);
		for(int i=1;i<=n;++i)++cnt[read(0)];
		if(n%2==0){
			for(int i=1;i<=m;++i)
				if(cnt[i]&1)fl=0;
			if(!fl)puts("NO");
			else{
				for(int i=n/2,j=1;i>=1;--i){
					ans[i]=j,ans[n-i+1]=j,cnt[j]-=2;
					if(cnt[j]==0)++j;
				}puts("YES");
				for(int i=1;i<=n;++i)printf("%lld ",ans[i]);
				printf("\n");
			}
		}
		else{
			int pos1=0;vec.clear();
			for(int i=1;i<=m;++i){
				if(cnt[i]==1){
					if(!pos1)pos1=i;
					else fl=0;
				}
				else if(cnt[i]&1)vec.push_back(i);
			}
			if(!fl)puts("NO");
			else{
				if(pos1)ans[(n+1)/2]=pos1,--cnt[pos1];
				else if(!vec.empty()){
					ans[(n+1)/2]=vec.back();
					--cnt[vec.back()],vec.pop_back();
				}else fl=0;
				if(!fl)puts("NO");
				else{
					int mid=(n+1)/2,len=vec.size()*3/2,l=1,r=len-1,pos=len;
					for(int i=1;i<=len;++i)b[i]=0;
					while(l<r){
						ans[mid-pos]=vec.back(),ans[l+mid]=vec.back(),ans[r+mid]=vec.back();
						cnt[vec.back()]-=3,vec.pop_back(),b[l]=1,b[r]=1,++l,r-=2,--pos;
					}l=pos,r=len-l;
					for(int i=len;i>=1;i-=2){
						if(b[i])break;
						ans[i+mid]=vec.back(),ans[mid-l]=vec.back(),ans[mid-r]=vec.back();
						cnt[vec.back()]-=3,vec.pop_back(),--l,--r;
					}
					for(int i=1,j=len+1;i<=m;++i){
						while(cnt[i]){
							if(j==mid){
								fl=0;
								break;
							}ans[mid-j]=i,ans[mid+j]=i,cnt[i]-=2,++j;
						}if(!fl)break;
					}
					if(!fl)puts("NO");
					else{
						puts("YES");
						for(int i=1;i<=n;++i)printf("%lld ",ans[i]);
						printf("\n");
					}
				}
			}
		}for(int i=1;i<=m;++i)cnt[i]=0;
	}
	return 0;
}
```
