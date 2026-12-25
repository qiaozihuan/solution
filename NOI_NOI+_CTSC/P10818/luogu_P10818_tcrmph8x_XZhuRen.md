规定：下文把 $rand()$ 写作 $Rand(x)$，且意义为对 $x$ 进行一次代码中的操作。

首先我们可以通过倒推得到每一个随机值 $K_{i}\equiv Rand()\pmod i$。

然后发现对于不同的 $i$，$Rand()$ 每一位的取值来源于原始 $x$ 不同的位的异或和。

考虑每一个初始位 $i$ （从 $1$ 开始）对一个 $Rand()$ 值的贡献，这个东西直接递推求出，记为 $base_{i}$，初始为 $2^{(i-1)}$，递推一次即是 $Rand(base_{i}) \to base_{i}$。

现在求出了所有的 $base$，考虑异或意义下的高斯消元，这个是关于二进制位的，所以我们考虑每个 $i$ 中有用的部分，即 $lowbit(i)$，把 $K_{i}\bmod lowbit(i)\to K_{i}$，这样对于 $2^{(j-1)}< lowbit(i)$ 的每一位 $j$ 都可以列出方程，总共有 $\log_{2}{lowbit(i)}$ 个方程，经打表可得最终方程在 $n=66$ 时就取满了（共需要 $64$ 个）。

题目中 $n\ge 50$，所以直接搜索就行（自由元数量为 $17$）。

时间复杂度 $\mathcal{O}(2^{c}n+V^{3})$，$n>66$ 时时间复杂度 $\mathcal{O}(V^{3}+n)$，其中 $c$ 为自由元个数，$c\le 17$，$V=64$。

注意高斯消元的最后要求值，所以最好用约旦消元法，把整个矩阵消成对角矩阵，第 $i$ 行就代表第 $i$ 主元的取值，这样方便 $dfs(frees)$ 的操作和 $getnum()$ 求值，直接对位乘求和就好。

Code：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
const int SK=120;
typedef uint64_t ll1;
#define int ll1
ll1 Rand(ll1 x){x^=x<<13;x^=x>>7;x^=x<<17;return x;}
const ll1 _1=1;
ll1 base[SK];
void getbase(){//原始这一位对哪些位有贡献
	for(int i=1;i<=64;i++)base[i]=Rand(base[i]);
}
int n;
int a[N],b[N];
void init(){
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=0;i<64;i++)base[i+1]=_1<<i;
}
bool check(ll1 tx){
	ll1 x=tx;
	for(int i=1;i<=n;i++){
		b[i]=i;
		swap(b[i],b[Rand(x)%i+1]);
		x=Rand(x);
	}
	bool flag=1;
	for(int i=1;i<=n;i++)
		if(a[i]!=b[i])flag=0;
	return flag;
}
int ans=0;
int c[SK][SK];
int tot=0;
int totfree;//自由元数量
int frees[SK];
bool got[SK];//已经找到主元的行
namespace jordan{//高消
	void Swap(int x,int y){
		for(int i=1;i<=65;i++)swap(c[x][i],c[y][i]);
	}
	void fkof(int x,int y,int o){
		if(x==y)return;
		if(!c[y][o])return;
		for(int i=1;i<=65;i++)c[y][i]^=c[x][i];
	}
	ll1 getnum(){
		ll1 res=0;
		for(int i=1;i<=64;i++){
			res|=c[i][65]<<(i-1);
		}
		return res;
	}
	bool dfs(int now){
		if(now>totfree){
			if(check(getnum())){
				ans=getnum();
				return 1;
			}
			return 0;
		}
		int pos=frees[now];
		if(dfs(now+1))return 1;
		c[pos][65]=1;
		for(int i=1;i<=64;i++){
			if(i==pos)continue;
			if(c[i][pos])c[i][65]^=1;
		}
		if(dfs(now+1))return 1;
		c[pos][65]=0;
		for(int i=1;i<=64;i++){
			if(i==pos)continue;
			if(c[i][pos])c[i][65]^=1;
		}
		return 0;
	}
	void calc(){
		totfree=0;tot=max(tot,(ll1)64);//每个主元
		for(int i=1;i<=64;i++)got[i]=0;
		for(int now=1;now<=64;now++){
			for(int i=1;i<=tot;i++){//找到一行合理的
				if(got[i])continue;//已经找到主元的行，用不了
				if(c[i][now]){Swap(i,now);break;}
			}
			if(!c[now][now]){
				frees[++totfree]=now;got[now]=0;
				continue;//这个是自由元
			}
			got[now]=1;
			for(int i=1;i<=tot;i++){
				fkof(now,i,now);
			}
		}
		dfs(1);
	}
}
int bot[N];
int K[N];//余数
void work(){
	memset(c,0,sizeof(c));
	for(int i=1;i<=n;i++)bot[a[i]]=i;
	for(int i=n;i;i--){
		K[i]=bot[i];
		swap(a[bot[i]],a[i]);
		bot[a[bot[i]]]=K[i];
		bot[i]=i;K[i]--;
	}
	for(int i=1;i<=n;i++)swap(a[i],a[K[i]+1]);
	ans=1;
	tot=0;
	for(int now=1;now<=n;now++){
		getbase();
		if((now&1)||tot>=64)continue;//是可以取的位置
		int mod=((now)&(-now));
		K[now]%=mod;
		for(int o=1,bt=0;o<mod&&tot<64;o<<=1,bt++){
			++tot;
			for(int i=1;i<=64;i++)
			c[tot][i]=(base[i]>>bt)&1;//对这一位的贡献
			c[tot][65]=(K[now]>>bt)&1;
		}
	}
	jordan::calc();
	cout<<ans<<'\n';
}
signed main() {
	init();
	work();
}
```
