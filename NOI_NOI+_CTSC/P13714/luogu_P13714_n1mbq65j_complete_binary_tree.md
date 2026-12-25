> Hard ver. 与 Easy ver. 做法完全不同。

验题人题解。

## Subtask 1

爆搜。~~由 Easy ver. 得~~每个数字最多只会被操作一次。枚举全排列即可。$O(n \cdot n!)$。

## Subtask 2

~~我也不是到有什么神奇的做法能只拿 30 pts~~，可能是给写挂的人的？

## Subtask 3

显然可以建出 $2^k$ 个点，$2n$ 条边跑 Dijkstra，复杂度 $O(2^knk)$（$O(4^kk)$）。

## Subtask 4

不难发现，每一位的最后一次“有效操作”的更改才会被保存。这里的“有效操作”指 $\text{and } 0$ 和 $\text{or } 1$。 

考虑 $y$ 往 $x$ DP，假设 $f_S$ 为**已经确定的集合**（也就是**后面会被有效操作的集合**）为 $S$ 的最小代价。那么可以枚举子集 $S \subseteq T$ 转移，转移要满足以下条件：

1. $\complement_UT$ 被**无效操作**（$\text{and }1$ 或 $\text{or }0$）；

2. $\complement_TS$ 被**正确操作**（即这次操作以后 $S$ 集合中的位置变为正确（即 $y$ 的相应位置的值）；

3. $S$ **任意操作**。因为 $S$ 会**在后面被正确操作**，所以在此被如何操作无关紧要。

设满足这三种状态的操作代价**最小值**为 $a$，则 $f_S \leftarrow f_T+a$。

这三种状态可以看成三进制数，如 $0$ 代表无效操作、$1$ 代表正确操作，$2$ 代表任意操作。只需预处理出所有的 $3^k$ 种状态，转移就可以从 $O(n)$ 变为 $O(1)$。

我们可以对于每个 $\text{and}$ 和 $\text{or}$ 操作指定它的每一位（如当前要加入的是 $\text{and}$ 操作，那么钦定 $\text{and } 0$ 是无效操作，而 $\text{and }1$ 则要看 $y$ 的这一位是否是 $1$ 来钦定它是正确/错误操作）。

此时我们发现任意操作既可以是错误操作也可以是正确和无效操作，然而我们钦定的时候却没有把后两种操作钦定为任意操作。所以我们要把这些操作转移过来。

直接枚举子集转移肯定是 $O(4^k)$ 以上的复杂度，无法接受。于是可以使用高维前缀和优化，做到 $O(3^kk)$（或者 $0,1$ 分开考虑做到 $O(2^kk)$），两者都可以通过。

最终统计答案直接取 $\displaystyle\min_{S \subseteq T} f_T$，其中 $S$ 代表 $x,y$ 中二进制相同位的集合的**补集**。

代码：（直接高位前缀和转移的 $O(3^kk)$，代码中的枚举子集转移的子集含义与题解中相反）

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=43046722+1,NN=(1<<16)+1;
typedef long long ll;
int t,n,k,x,y,a[NN],b[NN],c[NN],d[NN],f[N],_3n[33];
ll dp[NN];
inline ll mul_3_1(int x){ //返回三进制数，如果x的二进制该位为 1 那么三进制该位为 1，否则为 0。
    int ret=0;
    for(int i=k-1;i>=0;--i){ret*=3;if(x&(1<<i))ret+=1;}
    return ret;
}
inline ll mul_3_2(int x){ //返回三进制数，如果x的二进制该位为 1 那么三进制该位为 2，否则为 0。
    int ret=0;
    for(int i=k-1;i>=0;--i){ret*=3;if(x&(1<<i))ret+=2;}
    return ret;
}
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>t;
	_3n[0]=1;
	for(int i=1;i<=20;++i)_3n[i]=_3n[i-1]*3; //3^x 预处理
    for(;t--;){
        cin>>n>>k>>x>>y;
        for(int i=0;i<(1<<k);++i)dp[i]=1e18;
        for(int i=1;i<=n;++i)cin>>a[i];
        for(int i=1;i<=n;++i)cin>>b[i];
        for(int i=1;i<=n;++i)cin>>c[i];
        for(int i=1;i<=n;++i)cin>>d[i];
        
        int _3k=_3n[k];
        for(int i=0;i<=_3k;++i)f[i]=1e18+1;

        //&a[i] 预处理
        for(int i=1;i<=n;++i){
            int x=0;
            for(int j=k-1;j>=0;--j){
                x*=3;
                if(!(a[i]&(1<<j))){ //如果这位是 0 才有贡献
                    if(y&(1<<j))x+=2; //错误操作，2
                    else x+=1; //正确操作，1
                }
                //其它是无效操作，0
            }
            f[x]=min(f[x],c[i]);
        }

        //|b[i] 预处理
        for(int i=1;i<=n;++i){
            int x=0;
            for(int j=k-1;j>=0;--j){
                x*=3;
                if((b[i]&(1<<j))){ //如果这位是 1 才有贡献
                    if(!(y&(1<<j)))x+=2; //错误操作，2
                    else x+=1; //正确操作，1
                }
                //其它是无效操作，0
            }
            f[x]=min(f[x],d[i]);
        }

        //由于 0,1 都可以转移为 2，高维前缀和优化
        for(int i=0;i<k;++i){ //对每维都做一遍前缀和
			for(int j=2*_3n[i];j<_3k;++j){
				if(j/_3n[i]%3==0)j+=2*_3n[i]; //常数优化
				if(j/_3n[i]%3==2){
					f[j]=min(f[j],min(f[j-_3n[i]],f[j-2*_3n[i]])); //如果该位是 2，那么可以从 0,1 转移过来
				}
			}
		}
        dp[(1<<k)-1]=0;
        //dp，注意这里 dp[i] 的含义是未被钦定的集合为 i 的最小代价
        for(int i=(1<<k)-1;i>=0;--i){
            for(int j=i;;j=(j-1)&i){
				if(i==j&&!i)break;
				if(i==j)continue;
                //j无效 i^j有效 ((1<<k)-1)^i任意
                int tmp=mul_3_1(i^j)+mul_3_2(((1<<k)-1)^i);
                if(f[tmp]<=1e9)dp[j]=min(dp[j],dp[i]+f[tmp]);
                if(!j)break;
            }
        }
        
        ll ans=1e18;
        //如果未被钦定的集合是 x=y 的位的集合的子集，那么可以更新答案。
        for(int i=0;i<(1<<k);++i){
            bool can=1;
            for(int l=0;l<k;++l){
                if((i&(1<<l))&&((x&(1<<l))!=(y&(1<<l))))can=0;
            }
            if(can)ans=min(ans,dp[i]);
        }
        cout<<(ans>=1e18?-1:ans)<<'\n';
    }
    return 0;
}
```
