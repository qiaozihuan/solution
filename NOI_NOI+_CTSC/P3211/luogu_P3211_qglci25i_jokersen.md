考虑异或的性质：二进制位之间相互独立。

可以按每一位分开考虑，设 $f_i$ 表示从 $i$ 走到 $n$ 当前考虑的位为 $1$ 的概率。

转移显然有：

$$
f_i=\frac{1}{|to_i|}\sum_{j\in to_i}
\begin{cases} 
f_j&w(i\to j)=0\\
1-f_j&w(i\to j)=1
\end{cases}
$$

其中 $w(u\to v)$ 表示 $u\to v$ 的边权该位上的值，$to_u$ 表示 $u$ 的出边指向的点的集合。

但图可能有环，直接 DP 没法保证无后效性。

但可以将所有结点的转移看作方程，用高斯消元解出所有状态的值即可。

---

然而有更好写的做法：

前面的推导过程和上一种一样，不过不用高斯消元消后效性。

注意到转移方程中有个 $\dfrac{1}{|to_i|}$，这意味着每过一个结点它对 $i$ 的贡献就会乘上一个 $<1$ 的系数，且由于是相乘很快收敛。

而题目只要求以浮点数形式输出，因此可以直接将状态分层迭代，转移时用上一轮的值即可。

```cpp
#include<bits/stdc++.h>
#define N 105
using namespace std;
using db=long double;
int n,m,k,V;db f[N],ans;
struct edge{int x,w;};
vector<edge>s[N];
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1,u,v,w;i<=m;i++){
		scanf("%d%d%d",&u,&v,&w);
		if(u^v) s[v].push_back({u,w});
		s[u].push_back({v,w});V=max(V,w);
	}
	for(int k=1;k<=V;k<<=1){
		memset(f,0,sizeof f);
		for(bool flag=false;!flag;){
			flag=true;
            for(int x=1;x<n;x++){
                db res=0;for(auto &[p,w]:s[x])
                    res+=w&k?1-f[p]:f[p];
            	res/=s[x].size();
                if(abs(res-f[x])*k>1e-8)
					flag=false;f[x]=res;
            }
        }ans+=f[1]*k;
	}printf("%.3Lf",ans);
	return 0;
}
```
