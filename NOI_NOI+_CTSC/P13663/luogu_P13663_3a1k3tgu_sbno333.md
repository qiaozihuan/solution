我们考虑 $f_i$ 是啥。

容易看出必然不比儿子乃至子树的值小。

进一步的，必然比所有儿子大。

更进一步的，比最大的儿子恰好大一，以上根据 mex 定义易得。

我们略微猜测或者打表即可看出 $f_i$ 即为距离最远的叶子的距离。

我们有每次添加一个叶子，都只对祖先影响，并且是连续的一段，并且和这个叶子挨着。

考虑实时维护 $f_i$，加叶子动态维护倍增数组，然后查找一个 $f_i$，满足是最后一个能被更新的。

接着就是链加 $1$，贡献使用树上前缀和计算即可。

重链剖分加树状数组即可。

注意到两只 $\log$ 过 $5\times10^6$ 即使开 4s 也过于渺茫，于是考虑换做法。

显然这种东西适合长剖。

为了复杂度正确，我们离线。

说到长剖，脑子里唯一想到的就是长剖合并。

与启发式合并类似的，但是每个地方不需要维护子树大小个位置，只需要维护最长深度，一个结论就是类似启发式合并每次只选择短儿子合并可以做到线性。

我们尝试去做。

考虑一个暴力的做法就是每个节点维护 $f_t=i$ 时，最早是从哪个询问开始的，记作 $dp_{t,i}$。

接着就是做后缀加，差分维护即可。

转移相当于每个儿子的数组全都向大移动一位，然后所有位置去最小值。

具体的，设儿子集合为 $S_t$。

$dp_{t,i}=\min_{v\in S}dp_{v,i-1}$。

接着就是枚举 $i$，去计算这个节点的贡献。

显然计算 $dp$ 数组可以长剖合并来达到正确复杂度（实现细节是开个 vector，倒着记录，然后长儿子末尾加一位，别的直接合并）。

瓶颈在于计算贡献需要被迫枚举。

我们回想重剖做法我们为什么能把这个优化掉，一个关键因素是树上前缀和，把一些节点一起处理。

所以我们每次处理一个节点，都把这个节点所在长链所有祖先一起处理，显然这个处理是有用的，不会之后再被干掉。

每枚举一个节点，由于到最远叶子距离增加一，在考虑短儿子之前，我们发现 $dp$ 数组除了 $dp_{t,0}$ 以外的位置都少贡献恰好一份，我们和长链祖先一块加一份就好，合并时如果贡献就动态去做答案差分序列的区间加（或者理解为把之前贡献干掉，然后加上现在贡献）。

于是做完了，复杂度 $O(n)$。

```cpp
#include<vector>
#include<cstdio>
using namespace std;
const int mod=1000000007;
int fa[5000009];
int n;
vector<int> s[5000009];
long long qz[5000009];
int rt[5000009];
int son[5000009];
int ped[5000009];
inline void dfs(int t){
	qz[t]+=qz[fa[t]];
	qz[t]%=mod;
	for(int v:s[t]){
		dfs(v); 
		if(ped[v]>ped[son[t]]){
			son[t]=v;
		}
	}
	ped[t]=ped[son[t]]+1;
} 
long long cf[5000009];
vector<int> dp[5000009];
int inn=-1;
int zz[5000009];
inline void did(int t){
	if(!son[t]){
		++inn;
		zz[t]=inn;
		dp[zz[t]].push_back(t);
		return;
	}
	for(int v:s[t]){
		did(v);
	}
	zz[t]=zz[son[t]];
	int z;
	z=dp[zz[t]].size()-1;
	cf[dp[zz[t]][z]]+=(qz[t]-qz[fa[rt[t]]]+mod);
	z++;
	dp[zz[t]].push_back(t);
	long long g;
	g=(qz[t]-qz[fa[rt[t]]]+mod);
	for(int v:s[t]){
		if(v==son[t]){
			continue;
		}
		int gg;
		gg=dp[zz[v]].size();
		for(int i=0;i<gg;i++){
			int d;
			d=dp[zz[v]].size()-i;
			if(dp[zz[t]][z-d]>dp[zz[v]][i]){
				cf[dp[zz[v]][i]]+=g;
				cf[dp[zz[t]][z-d]]+=mod-g;
				dp[zz[t]][z-d]=dp[zz[v]][i];
			}
		}
	}
}
inline int in()
{
    int k=0;
    char c=getchar();
    if(c<'0'||c>'9')
    {
        c=getchar();
    }
    while(c>='0'&&c<='9')k=k*10+c-'0',c=getchar();
    return k;
}
inline long long lin()
{
    long long k=0;
    char c=getchar();
    if(c<'0'||c>'9')
    {
        c=getchar();
    }
    while(c>='0'&&c<='9')k=k*10+c-'0',c=getchar();
    return k;
}
inline void out(int x)
{
    if(x<10)putchar(x+'0');
    else out(x/10),putchar(x%10+'0');
}
signed main(){
	n=in();
	qz[1]=in();
	//cin>>n>>qz[1];
	n++;
	for(int i=2;i<=n;i++){
		int x,a;
		//cin>>x>>a;
		x=in(),a=lin();
		fa[i]=x,qz[i]=a;
		s[x].push_back(i);
	}
	dfs(1);
	rt[1]=1;
	for(int i=1;i<=n;i++){
		for(int v:s[i]){
			rt[v]=v;
		}
		rt[son[i]]=rt[i];
	}
	did(1);
	for(int i=1;i<=n;i++){
		cf[i]+=cf[i-1];
		cf[i]%=mod;
	}
	for(int i=2;i<=n;i++){
		out(cf[i]);
		putchar('\n');
	}
	return 0;
}
```

本人人傻常数大，依靠评测机波动，本份代码大约 $10$ 次提交可以通过一次。
