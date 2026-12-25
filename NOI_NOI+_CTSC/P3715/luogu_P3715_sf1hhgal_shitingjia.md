[传送门](https://www.luogu.com.cn/problem/P3715)

### 题目思路

？！数据分治！？

$l \le 100$ 时，设 $dp_{i,j}$ 表示长度为 $i$，自动机节点编号 $j$ 时的方案数。与一些题目不同，此题转移时要加入完整的字符串。途中遇到忌讳词语就终止。

$l > 100$ 时，注意到基本词汇长度不超过 $2$，可以使用快速幂。

为了方便讲解，设：

- $A$：长度为 1 的基本词汇造成的转移矩阵
- $B$：长度为 2 的基本词汇造成的转移矩阵
- $I$：单位矩阵
- $O$：零矩阵

定义向量 $F_{i}$ 表示长度为 $i$ 的合法串在自动机各个状态上的方案数之和。

矩阵乘法中，定义状态向量

$$
V_{i}=\begin{bmatrix} F_{i} \\ F_{i-1} \end{bmatrix}
$$

则

$$
V_{i+1}=\begin{bmatrix} F_{i+1} \\ F_{i} \end{bmatrix}=\begin{bmatrix} A&B \\ I&O \end{bmatrix} \begin{bmatrix} F_{i} \\ F_{i-1} \end{bmatrix}
$$

转移即可。

强调一下：$A$ 和 $B$ 不是数字，是一个矩阵。请检查你的矩阵乘法的上界是否正确。

我必须再多说几句：这道题我调了很久的编译错误，因为每次运行就返回 `process exited after xxx seconds with return value 3221225725`。后来发现是数组开太多了。

### AC Code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=105,mod=1e9+7;
int n,m,l,cnt=1;
string s[N],S[N];
int dp[N][N];
long long tot;
struct Trie{
	int fail,son[30],fl;
}t[205];
struct node{
	long long g[205][205];
	void ch(){
		for(int i=0;i<=cnt*2+1;i++)
			g[i][i]=1;
	}
	void cl(){
		memset(g,0,sizeof(g));
	}
}M,ans,t1,c,res,tmp;//和CE斗争的证据
node operator *(const node& a,const node& b){
	c.cl();
	for(int i=1;i<=cnt*2+1;i++){//注意你的上界是什么
		for(int k=1;k<=cnt*2+1;k++){
			if(!a.g[i][k])	continue;
			for(int j=1;j<=cnt*2+1;j++){
				(c.g[i][j]+=a.g[i][k]*b.g[k][j])%=mod;
			}
		}
	}
	return c;
}
node qpow(const node& T,int b){
	tmp.cl();tmp=T;
	res.cl();res.ch();
	for(;b;b>>=1,tmp=tmp*tmp){
		if(b&1)	res=res*tmp;
	}return res;
}
void build(string x,int K){
	int pos=1;
	for(int i=0;i<x.size();i++){
		if(!t[pos].son[x[i]-'a']){
			t[pos].son[x[i]-'a']=++cnt;
		}
		pos=t[pos].son[x[i]-'a'];
	}
	if(K)	t[pos].fl=1;
}
void build_fail(){
	queue<int>q;
	for(int i=0;i<26;i++)	t[0].son[i]=1;
	t[1].fail=0;q.push(1);
	while(q.size()){
		int u=q.front();q.pop();
		for(int c=0;c<26;c++){
			int v=t[u].son[c];
			if(!v){
				t[u].son[c]=t[t[u].fail].son[c];
				continue;
			}
			t[v].fail=t[t[u].fail].son[c];
			t[v].fl|=t[t[v].fail].fl;
			q.push(v);
		}
	} 
}
int find(string x,int pos){
	if(t[pos].fl)	return -1;
	for(int i=0;i<x.size();i++){
		pos=t[pos].son[x[i]-'a'];
		if(t[pos].fl)	return -1;
	}return pos;
} 
signed main(){
	ios::sync_with_stdio(0),cin.tie(0);
	cin>>n>>m>>l;
	for(int i=1;i<=n;i++){
		cin>>s[i];
		build(s[i],0);
	}
	for(int i=1;i<=m;i++){
		cin>>S[i];
		build(S[i],1);
	}
	build_fail();
	if(l<=100){
		dp[0][1]=1;
		for(int i=0;i<=l;i++){
			for(int j=1;j<=cnt;j++){
				if(!dp[i][j])	continue;
				for(int k=1;k<=n;k++){
					if(i+s[k].size()>l)	continue;
					int pos=j,flag=1; 
					for(int k1=0;k1<s[k].size();k1++){
						pos=t[pos].son[s[k][k1]-'a'];
						if(t[pos].fl){//忌讳词语
							flag=0;break;
						}
					}
					if(flag)	(dp[i+s[k].size()][pos]+=dp[i][j])%=mod;
				}
			}
		}
		tot=0;
		for(int i=1;i<=cnt;i++)	(tot+=dp[l][i])%=mod;
		cout<<tot;
		return 0;
	}
	M.cl();//初始化
	for(int i=1;i<=cnt;i++)	M.g[i+cnt][i]=1;//I
	for(int i=1;i<=cnt;i++){
		for(int j=1;j<=n;j++){
			if(s[j].size()==1){
				int y=find(s[j],i);
				if(y!=-1)	M.g[i][y]++;//A
			}
			else{
				int y=find(s[j],i);
				if(y!=-1)	M.g[i][y+cnt]++;//B
			}
		}
	}
	ans.cl();ans=qpow(M,l);
	t1.cl();
	t1.g[1][1]=1;
	ans=t1*ans;//乘法的顺序！
	for(int i=1;i<=cnt;i++){
		(tot+=ans.g[1][i])%=mod;
	}
	cout<<tot;
	return 0;
}
```
