啊其实是很板子的一个题。   
~~啊我是不会告诉你我降智交了一堆错解的。~~    
~~我更不会告诉你这玩意儿因为别的题做惯了因此做错的。~~

## 思路
充分理解下题意，把一堆括号序列组到一起拼成一个括号匹配字符串，求长度的最大值。

显然此处有一个 trick，对于一个括号序列 $S$，将`(`变为 $1$，将`)`变为 $-1$，得到一个数列 $s$。   
则对于一个括号匹配字符串，$\sum_{j=1}^is_j \ge 0$， 其中 $1\le i\le |S|$，且 $\sum_{i=1}^{|S|}s_i=0$。   
而满足后面这一串要求的括号序列就是括号匹配字符串。
:::info[证明]
这是比较显然的，因为如果存在一个前缀不满足要求，也就是说对于这个前缀，一定会有多个右括号没匹配上，也不可能后面的左括号跟前面的右括号匹配。    
对于第二个条件，也是显然的，如果不是那肯定有一个括号没有被匹配上。  
证明了满足后面这一串要求的括号序列就是括号匹配字符串。

---
对于一个括号匹配字符串，显然，空字符串满足上面一串要求。   
对于拼接操作 $P=AB$，可得 
$$\sum_{j=1}^{i}p_j=\sum_{j=1}^{i}a_j\ge 0,1\le i\le |A| \\ 
\sum_{j=1}^{i}p_j=\sum_{j=1}^{|A|}a_j+\sum_{j=1}^{i-|A|}b_j=\sum_{j=1}^{i-|A|}b_j\ge 0,|A|\lt i\le |A|+|B|=|P|\\
\sum_{j=1}^{|P|}p_j=\sum_{j=1}^{|A|}a_j+\sum_{j=1}^{|B|}b_j=0$$
满足上述要求。    
对于 $P=(A)$，可得
$$p_1=1\\
p_{|P|}=-1\\
\sum_{j=1}^ip_j=p_1+\sum_{j=1}^{i-1}a_j\ge 0,2\le i\lt |P|\\
\sum_{i=1}^{|P|}p_i=p_1+p_{|P|}+\sum_{i=1}^{|A|}a_i=0$$
所以可证一个括号匹配字符串满足上面要求。
:::
对于第一个条件，可以转化为 $\min_{i=1}^{|s|}(\sum_{j=1}^is_j) \ge 0$。  

---
对于一个字符串，考虑如果它放进里面，前面的字符串需要满足什么要求。   
发现只跟前面的 $\sum_{i=1}^{|A|}a_i$ 有关，设为 $t$。   
记录一下当前碎片的 $x=\sum_{j=1}^{|s|}s_j,y=\min_{i=1}^{|s|}(\sum_{j=1}^is_j)$。   
考虑什么时候能放的进去，不难发现 $t+y$ 为**可能**的前缀和最小值，因此 $t\ge -y$。   
之后，$t$ 变为 $t+x$。   
可以对当前的 $t$，作为一个 dp 维度，即设立 $dp_{i,j}$ 表示遍历到第 $i$ 个碎片 $t=j$ 时的最大长度。   
转移方程为：   
$$dp_{i,j+x_i}=\max(dp_{i-1,j+x_i},dp_{i-1,j}+|s_i|),j\ge -y_i$$

---
然后发现是错的，因为我们并没有选择一个很好的顺序。   
此时使用邻项交换法，对于 $i,j$，可以分别 $i$ 前 $j$ 后和 $j$ 前 $i$ 后的 $t$ 的限制：
$$\begin{align}
t\ge \max(-y_i,-y_j-x_i)\\
t\ge \max(-y_j,-y_i-x_i)
\end{align}$$
我们希望 $t$ 的限制能更宽泛，所以如果最优情况是 $i$ 前 $j$ 后，则 $\max(-y_i,-y_j-x_i)<\max(-y_j,-y_i,-x_i)$。   
所以按照这个排序就行了。
```cpp
#include <bits/stdc++.h>
#define SACRIFICING using
#define THE namespace
#define ROOK std
SACRIFICING THE ROOK;
typedef long long ll;
int n;
struct node{
	int d,len,minn;
}a[3009];
bool cmp(node x,node y){
    return max(-x.minn,-y.minn-x.d)<max(-y.minn,-x.minn-y.d);
}
int dp[900009],ndp[900009];
int main(){
	cin>>n;
	ll sum=0;
	for(int i=1;i<=n;i++){
		string tmp;
		cin>>tmp;
		a[i]={0,tmp.size(),1000};
		sum+=a[i].len; 
		for(char c:tmp){
			a[i].d+=1-2*(c==')');
			a[i].minn=min(a[i].minn,a[i].d); 
		}
       // cout<<tmp<<' '<<a[i].d<<' '<<a[i].minn<<'\n';
	} 
	sort(a+1,a+1+n,cmp);
	memset(dp,-1,sizeof(dp));
	dp[0]=0;
	memset(ndp,-1,sizeof(ndp));
	for(int i=1;i<=n;i++){
		for(int j=max(-a[i].minn,0);j<=sum;j++){
			if(dp[j]==-1)continue;
			ndp[j+a[i].d]=max(ndp[j+a[i].d],dp[j]+a[i].len);
		}
		for(int j=0;j<=sum;j++){
			dp[j]=max(dp[j],ndp[j]);
			ndp[j]=-1;
            //cout<<dp[j]<<' ';
		}
	}
	cout<<dp[0];
	return 0;
}

```
哦原来我交换做习惯了写成 $\min$ 了呢，啊。
