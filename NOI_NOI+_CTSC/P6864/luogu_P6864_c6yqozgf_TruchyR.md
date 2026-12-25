### 更新
修掉了某个 hack，挂掉的原因是层数可以到 $n+1$。

## Part 1 思路
观前提醒：本片题解是神秘树状数组+二分做法！  
这道题配得上紫。  
### Subtask 4
先考虑 $op\in\{1,2\}$ 的 Subtask 4：  
- 容易发现 $op=2$ 时对答案的贡献有且只有 $1$（全选的方案）。  
- $op=1$ 时，对答案的贡献是在上一个 $op=2$ **及以后**的操作数和。  

这部分有些题解讲的很清楚，可以去参考一下。  
### Subtask 4 更改
加入 $op=3$ 的操作后，我么需要先修改一下之前的方案：  
对于 $op=2$ 的操作，一定会有一层括号将之前的括号全部括住！  
将操作作为节点及编号，连接成树后会发现：  
- **一个节点的儿子中，只有编号最小的儿子可能不是叶子结点**。  
**且，编号最小的儿子是** $op=2$ **的操作，其余的为** $op=1$ **的操作**。    
建议自己造几组样例观察一下。


所以我们可以定义第 $i$ 次操作加入的括号的深度为 $deep_i$ （$deep_0=1$，为初始字符串）。  
至于得出这个数组，定义一个变量，遇到 $op=2$ 的操作将这个变量 $+1$ 即可。  
为了更新答案时统计方便，我们使用两个数组（单点改区间查）：  
- $c_i$ 代表 $op=2$ 且 $deep=i$ 的操作是否被撤销，**未被撤销为** $1$。  
- $d_i$ 代表 $dep=i$ 的操作有几个未被撤销。

### 更改后的 $op\in\{1,2\}$ 的操作
对于 $op=2$ 的操作，计算方式不变。  
对于 $op=1$ 的操作（设操作编号为 $p$）：  
- 找到一个最小的 $l$，满足 $\sum_{i=l}^{M}c_i=0$。 
- 所有满足 $l\leq deep_i\leq deep_p$ 且未被撤销的操作 $i$ 的总数为**增加**的答案。  
这么做的原因是中途部分 $op=2$ 的操作可能被撤销。

### 撤销/还原 $op=1$ 的操作  
以下设撤销/还原的操作编号为 $N$，$deep=M$。  
发现，撤销 $op=1$ 的操作的时候，根据前文的做法，我们可以这么计算答案：  
- 找到一个最小的 $l$，满足 $\sum_{i=l}^{M}c_i=0$。  
- 找到一个最大的 $r$，满足 $\sum_{i=M+1}^{r}c_i=0$。  
**这里 $M+1$ 是因为往深处跳不需要满足 $c_M=0$**。
- 所有满足 $l\leq deep_i\leq r$ 且未被撤销的操作 $i$ 的总数为**减少**的答案。  
以上过程正确的原因是这些操作得到的括号在合并后，如果重新计算它们的 $deep$，它们的结果将会相同，并还原至前文的做法。   

还原操作的时候同理，只是把减少改为增加。  
### 撤销/还原 $op=2$ 的操作
以下设撤销/还原的操作编号为 $N$，$deep=M$。  
先看撤销的时候：  
- 二分部分与前文的撤销相同，不再赘述。  
- 下文令 $f_{l,r}$ 为所有满足 $l\leq deep_i\leq r$ 且未被撤销的操作 $i$。  
1. 考虑**增加**的答案：
- $f_{l,m-1}$，可以与 $f_{m,r}$ 共同贡献答案。  
2. 考虑**减少**的答案：
- 撤销的操作与 $f_{m.r}$ 原本对答案做出贡献，需要删去。 
- 撤销的操作作为最外层括号的方案原本对答案做出贡献，需要删去。 

还原操作的时候： 
1. 考虑**减少**的答案：
- $f_{l,m-1}$，可以与 $f_{m,r}-1$ 原本对答案做出贡献，需要删去。   
这里扣去的 $1$ 是还原的那一个方案。  
2. 考虑**增加**的答案：
- $f_{m,r}-1$ 与还原的操作共同贡献答案。  
- 撤销的操作作为最外层括号的方案贡献答案。 

然后这道题就被纯树状数组做完了，时间复杂度 $O(n\log^2{n})$。  
## Part 2 代码
代码中，$inv_i$ 代表编号为 $i$ 的操作是否被撤销，**被撤销为** $1$。  
```cpp
#include<bits/stdc++.h>
#define int long long
#define MX 300005
using namespace std;
int n,q,qq,l,r,res=1,ans=1,re=1,dep[MX],inv[MX],tp[MX],s[MX],Tp[MX];

int c[MX],d[MX];int lbt(int w){return w&-w;}//树状数组
void gt(int w,int ww){for(;w<=n+5;w+=lbt(w)) c[w]+=ww;}
int sm(int w){int cnt=0;for(;w;w-=lbt(w)){cnt+=c[w];}return cnt;}
void addD(int w,int ww){for(;w<=n+5;w+=lbt(w)) d[w]+=ww;}
int smD(int w){int cnt=0;for(;w;w-=lbt(w)){cnt+=d[w];}return cnt;}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n;dep[0]=1;addD(1,1);Tp[1]=0;c[0]=1;
	for(int i=1;i<=n;i++) gt(i,1);
	for(int i=1;i<=n;i++){
		cin>>q;
		if(q==1){//操作1
		    dep[i]=re;addD(re,1);tp[i]=i;
			l=1,r=re;
			while(l<r){
				int mid=(l+r)>>1;
				if(sm(re)-sm(mid-1)) l=mid+1;
				else r=mid;
			}r=r-inv[Tp[re]];
			ans+=(smD(re)-smD(r-1));
		}else if(q==2){//操作2
		    dep[i]=++re;addD(re,1);tp[i]=i;Tp[re]=i;
			ans+=(smD(re)-smD(re-1));s[i]=1;
		}else{//操作3
			cin>>qq; tp[i]=tp[qq];
			int N=tp[i]; int M=dep[N];
			if(!inv[N]){addD(M,-1);}
			    else{addD(M,1);}
			if(!inv[N] && s[N]) gt(M,-1);
			l=1,r=M;
			while(l<r){
				int mid=(l+r)>>1;
				if(sm(M)-sm(mid-1)) l=mid+1;
				else r=mid;
			}
			int L=r-1;
			l=M,r=re;
			while(l<r){
				int mid=(l+r+1)>>1;
				if(sm(mid)-sm(M)) r=mid-1;
				else l=mid;
			}
			int R=l;
			if(s[N]){
				if(!inv[N]){
					ans+=(
						(smD(M-1)-smD(L-1))*(smD(R)-smD(M-1))
						-(smD(R)-smD(M-1)+1)
					);
				}else{
					ans-=(
						(smD(M-1)-smD(L-1))*(smD(R)-smD(M-1)-1)
						-(smD(R)-smD(M-1))//这里将题解提到的贡献合并了
					);
				}
			}else{
			    //前面 L->L-1，这里视情况还原
			    L=L+1-inv[Tp[L+1]];
				if(inv[N])
					ans+=(smD(R)-smD(L-1));
				else
					ans-=(smD(R)-smD(L-1)+1);
			}
			if(inv[N] && s[N]) gt(M,1);
			inv[N]^=1;//撤销/还原方案
		}cout<<ans<<'\n';
	}
	return 0;
}
```
