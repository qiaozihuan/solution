赛场上想到了一个做法，虽然还是 dp，但是优化方向与目前的题解都不同，可惜写得丑被卡常了。  

## 题意

> 给定 $n,m$，一个长为 $n$ 的区间序列 ${[l_1,r_1],[l_2,r_2]\ldots[l_n,r_n]}$ 合法当且仅当：  
> 1. $\forall i\in [1,n],1\le l_i\le r_i\le m$。  
> 2. $\forall i\in [1,n-1],[l_i,r_i]\cap[l_{i+1},r_{i+1}] \neq \emptyset$。  
> 
> 求合法序列个数对给定质数 $p$ 取模的结果。  

## 解法

我们对于每个可能的开头按照以其开头的合法序列画出一棵树来，以样例 $n=3,m=2$ 为例，可以画出：  

![](https://cdn.luogu.com.cn/upload/image_hosting/22qpx5mv.png)  

显然答案就是这三棵树中叶子节点的数量。  
另外可以发现：对于相同的结点来说，其子结点也相同；而如果高度也相同的话，则其子树内的叶子结点数也相同。  
更进一步的，设 $w_{i,l,r}$ 为以第 $i$ 层 $[l,r]$ 为根的子树内叶子结点的数量，则答案就等于 $\sum_{l=1}^{n}\sum_{r=l}^{n} w_{1,l,r}$。  
还可以发现的是，直接计算子结点似乎不可行，因为总共有 $\frac{m\times(m+1)}{2}$ 棵树，每棵树又有 $n$ 层，实在是不好找规律。所以思考如何求出 $w_{i,l,r}$。  
首先显然的是 $w_{n,l,r}\gets 1$，都在最底层了肯定是叶子结点。  
略微思考可以得出转移式：  
$$ w_{i,l,r}\gets \sum_{r'=l}^{r}\sum_{l'=1}^{r'} w_{i+1,l',r'}$$  
于是 $O(nm^4)$ 的做法就出来了，可以使用滚动数组优化，代码此处略。  

我们思考一下如何优化上述式子，可以想到 $w_{i,l,r}$ 相比起 $w_{i,l,r-1}$ 来说只多了 $\sum_{r'=r}^{n} w_{i+1,r,r'}$ 这一部分，而这无疑可以优化：我们令 $sum_l\gets \sum_{r=l}^{n} w_{i+1,l,r}$，则 $w_{i,l,r}\gets w_{i,l,r-1}+sum_{r}$。  
现在考虑如何计算 $w_{i,l,l}$，它的结果来源于所有包含 $[l,l]$ 的区间，发现这可以使用差分维护。也就是说，设差分数组 $tub$，令 $\forall 1\le l\le r\le n,tub_{l}\gets tub_{l}+w_{i+1,l,r}$ 并且 $tub_{r+1}\gets tub_{r+1}-w_{i+1,l,r}$，最后对 $tub$ 数组做一遍前缀和，则 $w_{i,l,l}\gets tub_l$。  
发现上面提到的都可以在 $O(m^2)$ 的时间内计算出来，所以总时间复杂度为 $O(nm^2)$。  
另外在实现中可以简化掉 $w$ 的第一维，只保留 $w_{l,r}$，主要代码如下：  
```cpp
#define per(i,a,b) for(int i=(a);i<=(b);i++)
#define rep(i,b,a) for(int i=(b);i>=(a);i--)
inline int gmod(int x){
	return (x<0?x+mod:(x<mod?x:(x<(mod<<1)?x-mod:x%mod)));
}
...
rep(round,n-1,1){
	fill(tub+1,tub+m+2,0);
	per(i,1,m) per(j,i,m){
		tub[i]=gmod(tub[i]+w[i][j]);
		tub[j+1]=gmod(tub[j+1]-w[i][j]);
	}
	per(i,1,m) tub[i]=gmod(tub[i]+tub[i-1]);
	per(i,1,m){
		w[i][i]=tub[i];
		per(j,i+1,m) w[i][j]=gmod(w[i][j-1]+sum[j]);
	}
    per(i,1,m){
	    sum[i]=0;
	    per(j,i,m) sum[i]=gmod(sum[i]+w[i][j]);
	} 
}
```
这样可以拿到 40pts 的好成绩！但是还不够。  

我们观察一下上面的代码，可以发现能对 $tub_{l}$ 产生影响的只有左端点为 $l$ 的区间，能对 $tub_{r+1}$ 产生影响的只有右端点为 $r$ 的区间，显然这部分可以优化。  
我们令 $suml$ 为原先的 $sum$，意义一样；另外再设 $sumr$，令 $sumr_r\gets \sum_{l=1}^{r} w_{l,r}$（这里的 $w_{l,r}$ 还是下一层的），意义和 $suml$ 正好相反。则 $tub_i\gets suml_i-sumr_{i-1}$，再做一遍前缀和。
这部分的时间复杂度降到了 $O(m)$，接着看下一部分。  
考虑如何快速计算 $suml,sumr$，发现必须去掉 $w_{l,r}$，不然时空复杂度降不下来。  
所以我们考虑从下一层的 $suml',sumr'$ 计算而来，因为在第 $n$ 层时这两个是相当好求的，此时 $suml_i\gets m-i+1,sumr_i\gets i$。  
我们思考一下当前的 $suml,sumr$ 和下一层的 $suml',sumr'$ 有何关联，以 $suml$ 为例：  
$$suml_l\gets \sum_{r=l}^{n} w_{l,r} \\w_{l,r}\gets \begin{cases}tub_{l} &\text{if }l=r\\w_{l,r-1}+suml'_{r} &\text{if }l<r\end{cases}$$  

优化是显然的，我们令 $suf_{i}\gets suf_{i+1}+suml'_{i}\times (m-i+1)$，则 $suml_i\gets suf_i+tub_i\times(m-i+1)$。  
类似的，我们令 $pre_{i}\gets pre_{i-1}+sumr'_{i}\times i$，则 $sumr_i\gets pre_i+tub_i\times i$。  
于是这一部分的时间复杂度也降为 $O(m)$。  
现在总时间复杂度为 $O(nm)$，可以通过此题。  

回顾一下，可以发现其他做法是尝试将 $dp_{i,l,r}$ 中的 $l$ 或 $r$ 优化掉，而此做法是尝试将 $dp_{i,l,r}$ 中的 $i$ 优化掉。  
因为笔者考场上并没有往 dp 方面想，所以优化方向较其他题解有些距离。  

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
namespace fisher{
#define int long long
#define per(i,a,b) for(int i=(a);i<=(b);i++)
#define rep(i,b,a) for(int i=(b);i>=(a);i--)
const int N=1e7+5;
int n,m,mod,ans;
int pre,suf,x,tub[N],suml[N],sumr[N];
inline int gmod(int x){
	return (x<0?x+mod:(x<mod?x:(x<(mod<<1)?x-mod:x%mod)));
}
void main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>m>>mod;
	per(i,1,m) suml[i]=(m-i+1),sumr[i]=i;
	rep(rs,n-1,1){
		per(i,1,m) tub[i]=gmod(tub[i-1]+suml[i]-sumr[i-1]);
		pre=suf=0;
		rep(i,m,1){
			x=suml[i];
			suml[i]=gmod(suf+tub[i]*(m-i+1));
			suf=gmod(suf+x*(m-i+1));
		}
		per(i,1,m){
			x=sumr[i];
			sumr[i]=gmod(pre+tub[i]*i);
			pre=gmod(pre+x*i);
		}
	}
	per(i,1,m) ans=gmod(ans+suml[i]);
	cout<<ans<<'\n';
}}
signed main(){
	fisher::main();
	return 0;
}
```
