~~我的天呐我能切 CTSC 了~~

[题目传送门](https://www.luogu.com.cn/problem/P4564)

首先我们设 $f_{i,j}$ 表示第 $i$ 个敌方单位被攻击了 $j$ 次的概率，初始 $f_{i,0}=1$。

对于每一个锁定操作，我们有如下转移（$f^{'}$ 表示转移后的 $f$）：
$$
\forall i<m_{id}\\
f_{id,i}\times p\to f^{'}_{id,i+1}\\
f_{id,i}\times(1-p)\to f^{'}_{id,i}
$$
然后每个人的期望生命值就搞定了。

我们再考虑结界操作，可以发现这个操作只跟每个敌方单位是否活着有关，而 $i$ 活着的概率我们已经知道是 $(1-f_{i,m_i})$ 了。

所以我们再设 $g_{i,j}$ 表示在结界操作的前 $i$ 个人中，有 $j$ 个人存活的概率，设操作的第 $i$ 个人为 $a_i$，转移式如下：
$$
g_{i,j}=g_{i-1,j}\times f_{a_i,m_{a_i}}+g_{i-1,j-1}\times(1-f_{a_i,m_{a_i}})
$$
初始时 $g_{0,0}=1$。

然后我们发现我们只能求出总共有 $i$ 个人活下来的概率，但不能求包括 $a_j$ 总共有 $i$ 个人活下来的概率。

这时我们发现 $a_i$ 的顺序是无关紧要的，所以我们假设 $a_j$ 在最后一个，求出现在的 $g_{k-1}$，剩下的就是好做的了（把转移式中 $g_{i-1,j}$ 那一项删掉在转移一次得到 $g_k$ 就可以了）。

我们发现 $g_{k-1,k}=0$，而对于 $g_{k-1,i}(i<k)$，则有 $g_{k-1,i}=\frac{g_{k,i+1}-g_{k-1,i+1}\times f_{a_i,m_{a_i}}}{(1-f_{a_i,m_{a_i}})}$（由上面转移式得出），注意特判 $(1-f_{a_i,m_{a_i}})=0$ 的情况，此时该单位一定死掉，答案为 $0$。

然后你惊奇的发现你切了一道紫，时间复杂度 $\mathcal{O}(Cn^2+qn)$。

Code

```cpp
#include<bits/stdc++.h>
using namespace std;
using u64=unsigned long long;
const int N=205,M=105;
const u64 P=998244353;
int n,q,op,p,a[N],m[N];
u64 f[N][M],u,v,g[N][N],tmp[N],inv[N];
u64 power(u64 a,u64 b){
	u64 r=1;
	for(;b;b>>=1,(a*=a)%=P)if(b&1)(r*=a)%=P;
	return r;
}signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;++i)cin>>m[i],f[i][0]=1,inv[i]=power(i,P-2);
	for(cin>>q;q--;){
		cin>>op>>p;
		if(op){
			g[0][0]=1;
			for(int i=1;i<=p;++i){
				cin>>a[i];
				for(int j=0;j<=i;++j){
					g[i][j]=f[a[i]][m[a[i]]]*g[i-1][j]%P;
					if(j)(g[i][j]+=(1-f[a[i]][m[a[i]]]+P)*g[i-1][j-1])%=P;
				}
			}for(int i=1;i<=p;++i){
				if(f[a[i]][m[a[i]]]==1){
					cout<<"0 ";
					continue;
				}u64 u=power((1-f[a[i]][m[a[i]]]+P)%P,P-2),res=0;
				tmp[p]=0;
				for(int j=p-1;~j;--j){
					tmp[j]=(g[p][j+1]-tmp[j+1]*f[a[i]][m[a[i]]]%P+P)%P;
					(res+=tmp[j]*inv[j+1])%=P,(tmp[j]*=u)%=P;
				}cout<<res<<' ';
			}cout<<'\n';
		}else{
			cin>>u>>v,(u*=power(v,P-2))%=P;
			for(int i=m[p]-1;i>=0;--i){
				u64 s=f[p][i];
				f[p][i]=s*(1-u+P)%P;
				(f[p][i+1]+=s*u)%=P;
			}
		}
	}for(int i=1;i<=n;++i){
		u64 r=0;
		for(int j=0;j<m[i];++j)(r+=f[i][j]*(m[i]-j))%=P;
		cout<<r<<' ';
	}
}
```
