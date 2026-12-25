设结点 $i$ 的答案为 $f(i)$，其祖先中从当前节点向上第 $j$ 个跳板节点为 $fa_{i,j}$，胜利概率 $win$，失败概率 $fail$，祖先中跳板个数 $cnt$。\
于是我们有：

$$
\begin{aligned}
f(i)
&=dep\cdot fail^{cnt}+\left(\sum_{j=1}^n win\cdot fail^{j-1}\cdot (f(fa_{i,j})+j)\right)\\
&=dep\cdot fail^{cnt}+\left(\sum_{j=1}^n win\cdot fail^{j-1}\cdot f(fa_{i,j})\right)+\left(\sum_{j=1}^n win\cdot fail^{j-1}\cdot j\right)\\
\end{aligned}
$$

这个式子第一项处理的是全部失败，等价于一步一步向上走的答案，算的是期望所以要乘上概率。\
第二项处理的是连续上跳失败，最终成功跳上某一个跳板节点，于是直接复用并统计答案即可。\
由于这个不容易前缀处理，我们把他拆成两项，也就是第二行的式子。

这个三项式中，第一项、第三项可以预处理，第二项可以用前缀优化去求，于是就线性做完了。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long double db;
const int N=1000009;
db p,Func[N],Ans[N],Pow[N],sum,tot;
int n,m,dep,cnt,st[N];
vector<int> k[N];
void dfs(int i,int f){
	db old_sum=sum;
	++dep,Ans[i]=(db)dep*Pow[cnt]+Func[cnt]+sum,tot+=Ans[i];
	if(st[i]) ++cnt,sum*=p,sum+=(1.0-p)*Ans[i];
	for(int j:k[i]) if(j!=f) dfs(j,i);
	if(st[i]) --cnt,sum=old_sum;
	--dep;
}
int main(){
	scanf("%d%d%Lf",&n,&m,&p),Pow[0]=1.0,Func[0]=0.0;
	for(int i=1;i<=m;i++) Pow[i]=Pow[i-1]*p,Func[i]=Func[i-1]+i*Pow[i-1]*(1.0-p);
	for(int i=1,l,r;i<n;i++) scanf("%d%d",&l,&r),k[l].push_back(r),k[r].push_back(l);
	for(int i=1,x;i<=m;i++) scanf("%d",&x),st[x]=1;
	dep=-1,dfs(1,0);
	printf("%.2Lf",tot/(db)n);
	return 0;
}

```
