$2025.9.10$ 修改错误，将涉及线段树部分的时间复杂度增添了 $\log |S|$。  
# 前言
听 chenzhe 说 KOI 的题目很适合 CSP-S 及以下同学食用，望风而来，结果大败而归。费尽周章弄懂做法后，作此题解浅浅纪念。  
特别鸣谢 dalao Needna 给予的无私全面指导和支持。  
参考资料：https://www.luogu.me/paste/fv7k6c57#
# 题目描述
给定长度为 $|S|$ 的由小写字母组成的字符串 $S$。求出由小写字母构成的字符串 $T$ 的 $\sum_{i=1}^{|S|}|\operatorname{ord}(S_i)-\operatorname{ord}(T_i)|$ 最小值。  
其中，$T$ 满足 $\forall i \in [1,|S|-1],\operatorname{ord}(T_i) \leq \operatorname{ord}(T_{i+1})$。  
同时支持 $q$ 次单点修改并求出修改后的最小值。  
数据范围：$1 \leq |S|,q \leq 100000$。
# 思路分析
## 1.基础动态规划（不考虑单点修改）
先不考虑单点修改，是一个显然的 DP。  
定义 $f_{i,j}$ 表示考虑到第 $i$ 个字符结尾字符的 ASCII 值小于等于 $j+97$ 的最小代价（$97$ 是字符 $a$ 的 ASCII 值），则有转移：$f_{i,j} \gets f_{i-1,j}+\max(0,\operatorname{ord}(S_i)-j-97)$ （因为 $f_{i,j}$ 是满足 $\operatorname{ord}(S_i) \leq j+97$ 的代价，所以第 $i$ 个字符只在 $\operatorname{ord}(S_i) \gt j+97$ 时产生实质代价）。  
时间复杂度 $O(|\Sigma||S|)$，其中 $|\Sigma|$ 为字符集大小。
## 2.线段树处理单点修改
如果加入单点修改，那么复杂度 $O(q|\Sigma||S|)$，无法接受，考虑优化。  
发现一个大区间的答案可以由两个子区间的答案转移而来，可以用线段树维护单点修改。  
具体来说，定义 $f_{u,i,j}$ 为节点 $u$ 的左端点字符大于等于 $i$，右端点字符小于等于 $j$ 的最小代价，则有转移：$f_{u,i,j} \gets \min_{0 \leq i \leq j \leq 25,i \leq k \leq j} \{f_{ls_u,i,k}+f_{rs_u,k,j}\}$，其中 $ls_u$ 表示 $u$ 的左子节点，$rs_u$ 表示 $u$ 的右子节点。  
时间复杂度 $O(|\Sigma|^3|S| \log |S|)$，仍然无法通过，需要优化。  
## 3.四边形不等式优化区间 DP
如果您熟悉区间 DP，并且了解四边形不等式的话，您就会发现上述转移能优化到 $O(|\Sigma|^2|S| \log |S|)$（如果涉猎较少，请自行了解）。  
具体实现这里不做赘述。  
仍然无法通过，所以还要优化。  
## 4.正解
**引理**：$\sum_{i=1}^{|S|} |\operatorname{ord}(S_i)-\operatorname{ord}(T_i)| = \sum_{i=0}^{25} \operatorname{bin}(S,i)$  
其中 $\operatorname{bin}(S,i)$ 表示将 $S$ 映射为二进制数组 $a$，数组 $b$ 的 $\sum_{i=1}^{|S|} |a_i-b_i|$。  
$\operatorname{bin}(S,i)$ 中，数组 $a$ 满足 $\forall k \in [1,|S|],a_k \gets \begin{cases} 1, & \operatorname{ord}(S_k) \geq i+97, \\ 0, & \operatorname{ord}(S_k) \lt i+97. \end{cases}$，数组 $b$ 满足 $\forall i \in [1,|S|-1],b_i \leq b_{i+1}$。

简单来说，就是维护一个二进制数组，其中：当原字符串中的字符大于等于 $i+97$ 时，对应位置为 $1$，否则为 $0$。  
然后原题的代价就会等价于将所有字符集内的二进制数组变为单调不降的代价。  
经过深入理解后，感性告诉我们这是正确的，如何证明呢？

**证明**：    
$\begin{aligned} \sum_{i=1}^{|S|}|\operatorname{ord}(S_i)-\operatorname{ord}(T_i)| &= \sum_{i=1}^{|S|} \sum_{c=97}^{122}|[\operatorname{ord}(S_i) \geq c] - [\operatorname{ord}(T_i) \geq c]| \\ &= \sum_{c=97}^{122} \sum_{i=1}^{|S|}|[\operatorname{ord}(S_i) \geq c] - [\operatorname{ord}(T_i) \geq c]| \\ &= \sum_{i=0}^{25} \operatorname{bin}(S,i)
\end{aligned}$

由引理得：
$$\begin{aligned} \min(\sum_{i=1}^{|S|}|\operatorname{ord}(S_i)-\operatorname{ord}(T_i)|) &= \min(\sum_{i=0}^{25} \operatorname{bin}(S,i)) \\ &= \sum_{i=0}^{25} \min(\operatorname{bin}(S,i)) \end{aligned}$$

那么问题就转化为分别维护 $25$ 个 $01$ 串单调不降的最小代价了（$\operatorname{bin}(S,0)$ 不用维护，因为 $\operatorname{bin}(S,0) = 0$ 恒成立）。  
$01$ 串的单调不降最小代价跟 $01$ 分界点有着密切联系。  
具体来说，我们在线段树上维护两个信息：$op_u,s0_u$，分别表示 $u$ 节点区间单调不降的最小代价和 $u$ 节点区间内 $0$ 的个数。这些是好维护的。  
然后 pushup 时，$s0_u = s0_{ls_u}+s0_{rs_u}$。$op_u$ 则要分别讨论 $01$ 分界点在左子区间和右子区间的情况，即有：$op_u = \min(op_{ls_u}+s0_{rs_u},op_{rs_u}+s1_{ls_u})$，其中 $s1_u$ 表示节点 $u$ 的区间内 1 的数量，可以由区间长度减去 $s0$ 得到。  
时间复杂度 $O(|\Sigma||S| \log |S|)$。

卡常细节：修改时可以先判断 $\operatorname{bin}(S,i)$ 中会改变的 $i$ 的取值范围，不用从 $0$ 到 $25$ 全部更新。
# 代码实现
```cpp
#include <cstdio>
#include <queue>
#include <cstring>
typedef long long ll;
void output(ll x){// 快输
	if(x>9)output(x/10);
	putchar(x%10^48);
}
inline int readx(){// 快读
	int x = 0,y = 1;char c = getchar();
	for(;c<48||c>58;c = getchar())if(c=='-')y = -1;
	for(;c>=48&&c<=58;c = getchar())x = (x<<1)+(x<<3)+(c^48);
	return x*y;
} 
const int N = 1e5+10,K = 26;
char s[N];
inline int min(int x,int y){return x<y?x:y;}
struct segment_tree{
	int op[N<<2][K],s0[N<<2][K];
	inline void pushup(int u,int l,int r,int mid,int pl,int pr){
		int ls = u<<1,rs = u<<1|1;
		for(int i = pl;i <= pr;i++){
			s0[u][i] = s0[ls][i]+s0[rs][i];
			op[u][i] = min(op[ls][i]+s0[rs][i],op[rs][i]+mid-l+1-s0[ls][i]); 
		}
	}
	void bd(int u,int l,int r){
		if(l==r){
			s[l]-='a';
			for(int i = 1;i <= 25;i++)s0[u][i] = s[l]<i;
			return;
		}int mid = l+r>>1;
		bd(u<<1,l,mid),bd(u<<1|1,mid+1,r);
		pushup(u,l,r,mid,1,25);
	}
	void my(int u,int l,int r,int pos,int pl,int pr){
		if(r<pos||l>pos)return;
		if(l==r&&l==pos){
			for(int i = pl;i <= pr;i++)s0[u][i] = s[l]<i;
			return;
		}int mid = l+r>>1;
		my(u<<1,l,mid,pos,pl,pr),my(u<<1|1,mid+1,r,pos,pl,pr);
		pushup(u,l,r,mid,pl,pr);
	}
	int qy(){
		int ans = 0;
		for(int i = 1;i <= 25;i++)ans+=op[1][i];
		return ans;
	}
}T;// 线段树
inline int max(int x,int y){return x<y?y:x; }
int main(){
	scanf(" %s",s+1);int n = strlen(s+1);
	T.bd(1,1,n);
	output(T.qy()),putchar('\n');
	int q = readx();char ch;
	while(q--){
		int pos = readx();scanf(" %c",&ch);ch-='a';int pl = max(1,min(s[pos],ch)),pr = max(1,max(s[pos],ch));// 仅更新被影响的二进制
		s[pos] = ch;
		T.my(1,1,n,pos,pl,pr);
		output(T.qy()),putchar('\n');
	} 
	return 0;
}
```
最后祝您：万事如意！（q'w'q)
