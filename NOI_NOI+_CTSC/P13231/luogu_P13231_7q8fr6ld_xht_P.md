前几天机房打了场模拟赛，这玩意被放在了 T4，无人通过。可见其毒瘤，赛后订正也花了我很大功夫。

为了加强理解，同时使我的工单更有说服力，作题解一篇。

主要是 DeaphetS 声称希望我们写这题题解。

## 思路

考虑第一个子任务，也即无负数元素的情况，可以先得到一些显然的结论。

首先如果往集合中多塞一个 $0$，那么所有子集和对应的方案数都会乘 $2$，因为你可以选择拿或者不拿。

于是，我们可以先算出集合中有几个 $0$，然后把这些 $0$ 的影响给除掉。

现在问题转化为所有元素都是正整数，要求构造对应集合。

注意到刚刚我们考虑 $0$ 的时候，“拿或不拿”这个字眼启发我们考虑背包 DP 的过程，即在上一次 DP 数组的基础上，将拿新数造成的贡献累加到对应的位置上。而进一步分析可以发现这相当于平移这个 DP 数组，再把平移后的新数组按位加到原数组上，这是一个很具有启发性的刻画。

但我们暂时不需要它，先注意到一些其它显然的性质，原集合中必然存在一个元素，其值为子集和的最大值减次大值，同时这个元素必定是最小的。发现困难，证明平凡。

所以我们可以通过这个性质先确定最小的集合元素，然后注意到背包 DP 中加入物品的影响是可以撤销的，那么我们做退背包，先撤掉这个最小的元素，然后得到新的子集和信息。这是一个子问题，递归处理即可。

至此，我们完成了第一个子任务。

考虑存在负数的时候会有什么不同？由于同时存在负数和正数，所以加入物品时子集和不具有单调性。简单来说，就是小的子集和可能由大的转移而来。我们原先找到的最小元素，其实只是某一个元素的绝对值，而这个绝对值是最小的。

但既然绝对值还是准的，那我们可以装作没有负数，先按照第一个子任务的做法把绝对值集合给算出来。

现在和子任务一的处境有什么不同？我们在递归计算集合元素绝对值的时候，边界状态是只剩下一个子集和信息，这个信息正常来说，它的和应该是 $0$，方案数应该是 $1$，即为空集。但是现在，它的和有可能是一个负数，但方案数应该是正常的。这是因为对于某些集合中为负数的元素，比方说 $-x$，如果我们要选取它，可以看作是令空集加上一个大小为 $-x$ 的初始值，然后它在选择时就等价于确定 $x$ 是否选取。选了 $x$ 就是没选 $-x$，反之亦然。

考虑我们只要把它调整成正常的空集信息，我们就完成了构造。如何调整？

观察上文我们找出的等价形式，发现它与真实集合的区别就仅仅是将所有的负数元素取反，并加上一个假想的初始值，大小为它们的和。那么如果要还原这个集合，就只需要把所有取反了的数给找出来。

现在问题变成了什么样？你处理出了一堆正整数，现在要选出其中一些数，使它们的和等于假想的初始值的相反数，要构造方案。不难发现，这里就是一个背包 DP 问题。

然后就做完了。

## 做法

先找出所有子集和形如 $2^k$ 的最大公因子，把它们除掉。

然后把当前所有子集的最大和减次大和给找出来，把它当作某个集合元素的绝对值，然后假装它是一个正整数，撤销它的贡献。重复此过程直至子集信息只剩一个。

取剩下这个子集和的相反数作为要凑的初始值，用先前找到的所有元素绝对值做背包 DP 去凑它，做的时候记录方案。

最后先按照 DP 时记录的方案把所有非零元素还原出来，然后把开始时找到的 $k$ 个 $0$ 扔进来。排个序就行了。

有一些细节：

- 多测清空。

- 方案要求字典序最小。

- 最后做背包 DP 的时候值域会炸，需要离散化，直接用题目给的子集和即可。

时间复杂度：$O(T\times(P\log P + n^2))$，其中 $P$ 是子集信息数，$ n $ 是最终集合大小。 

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
vector<int>val,v,ans;
int a[10005],b[10005],f[65][10005],frm[65][10005];
struct Node{int val,cnt;};vector<Node>vec,tmp;
bool cmp(Node x,Node y){return x.val<y.val;}
signed main(){
	int t=read(0);
	for(int cs=1;cs<=t;++cs){
		int n=read(0),cnt0=INF;
		for(int i=1;i<=n;++i)a[i]=read(0);
		for(int i=1;i<=n;++i)b[i]=read(0);
		for(int i=1;i<=n;++i){
			vec.push_back(Node{a[i],b[i]});
			if(a[i]<=0)v.push_back(-a[i]);
		}sort(vec.begin(),vec.end(),cmp),sort(v.begin(),v.end());
		for(Node nod:vec){
			int lg=0,tmpcnt=nod.cnt;
			while(!(tmpcnt&1))++lg,tmpcnt>>=1;
			cnt0=min(cnt0,lg);
		}for(Node &nod:vec)nod.cnt>>=cnt0;
		while((int)vec.size()>1){
			int len=vec.size();val.push_back(vec[len-1].val-vec[len-2].val);
			for(int i=0,j=0;i<len;++i){
				while(j<len&&vec[i].val+val.back()>vec[j].val)++j;
				if(j<len&&vec[i].val+val.back()==vec[j].val)vec[j].cnt-=vec[i].cnt;
			}tmp.clear(),swap(tmp,vec);
			for(int i=0;i<len;++i)if(tmp[i].cnt)vec.push_back(tmp[i]);
		}int m=-vec.back().val;
		sort(val.begin(),val.end()),f[0][0]=1;
		for(int i=1;i<=(int)val.size();++i){
			for(int j=0,k=0;j<(int)v.size();++j){
				while(k<(int)v.size()&&v[k]+val[i-1]<v[j])++k;
				if(k<(int)v.size()&&v[k]+val[i-1]==v[j]&&f[i-1][k])f[i][j]=1,frm[i][j]=k;
				else if(f[i-1][j])f[i][j]=1,frm[i][j]=j;
			}
		}
		for(int i=(int)val.size(),j=lower_bound(v.begin(),v.end(),m)-v.begin();i>=1;--i){
			if(frm[i][j]==j)ans.push_back(val[i-1]);
			else ans.push_back(-val[i-1]),j=frm[i][j];
		}
		for(int i=0;i<cnt0;++i)ans.push_back(0);
		sort(ans.begin(),ans.end());
		printf("Case #%lld: ",cs);
		for(int i:ans)printf("%lld ",i);
		printf("\n");
		for(int i=1;i<=(int)val.size();++i)
			for(int j=0;j<(int)v.size();++j)f[i][j]=0,frm[i][j]=0;
		val.clear(),v.clear(),ans.clear(),vec.clear(),tmp.clear();
	}
	return 0;
}
```
