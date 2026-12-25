### 思路

树为菊花图，故我们称度数大于 2 的点叫做**菊花中心**。

这有一个很重要的性质：

- 称**最终序列**的有效长度为：将**最终序列**中连续多个一样的数变成一个数形成的序列的长度。

  那么存在一个**最优最长序列**的**有效长度**最短。

:::info[一些定义]{open}
**最终序列**为题意中的总任务序列 $a$。

**最优最终序列**为答案最小的**最终序列**。
:::

:::info[性质证明]
设菊花中心为 $r$，则距离满足：

- $x = y$，$\text{dis(x,y)} = 0$。
- $x \ne y$ 且有一个是 $r$，$\text{dis(x,y)}= 1$。
- $x \ne y$ 且都不是 $r$，$\text{dis(x,y)}= 2$。

设最终序列压缩后为：

$$
t_1, t_2, \cdots, t_L
$$

其中相邻元素一定不同。$L$ 就是有效长度。

对于固定中心 $r$，先把所有相邻转移都按距离 $2$ 算。

内部有 $L-1$ 次转移，两个端点还要分别加上最远起点和最远终点。

所以先粗略算最终的总移动距离 $D$：

$$
D=2(L-1) + 2 + 2 = 2L + 2
$$

设 $cnt_r$ 是压缩序列中 $r$ 出现次数，则：

$$
D_r = 2L + 2 - 2cnt_c
$$

也就是：

$$
D_r = 2(L - cnt_r + 1)
$$

所以对于固定中心 $r$，答案只和压缩序列里非 $c$ 的元素数量有关。

考虑两个任务块拼接时：

```text
... x
x ...
```

如果前一个任务结尾和后一个任务开头相同，拼接后这两个 `x` 会压成一个。

这会让有效长度减少 1。

现在看这个操作对答案的影响。

假设拼接消掉的是数字 $x$。

对于某个固定中心 $r$：

- 如果 $x=r$，那么有效长度 $L$ 减少 $1$，$cnt_r$ 也减少 $1$，所以 $L - cnt_r$ 不变，答案不变。
- 否则，那么有效长度 $L$ 减少 $1$，$cnt_r$ 不变，所以 $L - cnt_r$ 减少 $1$，答案变小。

因此：**多做一次合法拼接合并，不会让任何中心下的答案变差。**

要么答案不变，要么答案更优。

因此：**一定存在一个最优最终序列，它的有效长度是最短的。**
:::

~~然后你随便维护一下就可以了，下课。~~

### 实现

其实知道结论并不好维护。

这里我从 GPT 那学了一个比较简单的维护方法（具体还是看代码吧，我写的很烂）：

把一个序列看作一个开头数字到结尾数字的一个单向边，那么就可以把问题看作规划路径使得**不连续的路径**的条数最少。

将开头结尾数字用并查集合并。并用 $de_i$ 记录数字 $i$ 作为开头结尾的情况：

$$
de_i=be_i-ed_i
$$

$be_i,ed_i$ 表示 $i$ 作为边的开头结尾的数量，做差可以把尽量把开头结尾一样的拼在一起。

那么数字 $i$ 最少可能有 $|de_i|$ 个元素在压缩后的最优序列中。

对于一个并查集连通块 $S$ 的总贡献：

$$
Sum_S=\sum_{u\in S} |de_u|
$$

如果 $Sum_S=0$ 的话，路径会形成环，明显不合法，所以 $Sum_S=0$ 时，就强制改为 $2$（路径开头结尾各一个）。

每个序列内部的固定贡献为 $in_i=2\times(L_i-1)$，$L_i$ 为序列 $i$ 压缩后的长度。

设 $cnt_x$ 为数 $x$ 在各个序列中相邻不同数的个数和。

则对于一个菊花中心 $r$ 的答案就为

$$
\begin{cases}
 
{\sum in_i}+{\sum Sum_S}-cnt_r-2,(Sum_{to_r}=0)\\
{\sum in_i}+{\sum Sum_S}-cnt_r-|de_r|,(Sum_{to_r}\ne 0)
\end{cases}
$$

其中 $to_r$ 表示 $r$ 所属的并查集连通块编号。

:::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+100;
int k,m;
int f[N];
int cnt[N],de[N];
bool vis[N];
int find(int x){
	if(x==f[x]) return x;
	return f[x]=find(f[x]);
}
void merge(int x,int y){
	x=find(x),y=find(y);
	if(x^y) f[x]=y;
}
int main(){
	cin>>k>>m;
	int base=0;
	for(int i=1;i<=m;i++) f[i]=i;
	for(int i=1;i<=k;i++){
		int len; cin>>len;
		vector<int> a; 
		for(int j=1;j<=len;j++){
			int x; cin>>x;
			if(a.size()&&a.back()==x) continue;
			a.push_back(x);
			base+=2;
			cnt[x]+=2;
		}
		base-=2;
		cnt[a[0]]--,cnt[a.back()]--;
		de[a[0]]++;
		de[a.back()]--;
		vis[a[0]]=vis[a.back()]=true;
		merge(a[0],a.back());
	}
	vector<int> rt;
	vector<int> mp(m+2,0);
	vector<int> sum(m+2,0);
	for(int i=1;i<=m;i++){
		if(!vis[i]) continue;
		int r=find(i);
		sum[r]+=abs(de[i]);
		if(!mp[r]){
			mp[r]=true;
			rt.push_back(r);
		}
	}
	for(int r:rt)
		if(sum[r]==0) base+=2;
		else base+=sum[r];
	int ans=0; 
	for(int i=1;i<=m;i++){
		int cur=cnt[i];
		if(vis[i]){
			int r=find(i);
			if(sum[r]==0) cur+=2;
			else cur+=abs(de[i]); 
		}
		ans=max(ans,cur);
	}
	cout<<base-ans+2;
	return 0;
}
```
:::
