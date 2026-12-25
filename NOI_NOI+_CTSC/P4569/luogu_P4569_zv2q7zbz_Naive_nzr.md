前言：这道题把初学者（比如我）不太容易快速建立熟练度的三个题型都练到了-- AC 自动机 概期 dp 较为复杂的矩阵快速幂。
 
[题目传送门](https://www.luogu.com.cn/problem/P4569)
##### 题目解释
其实在求一个长为 $len$ 的串，每一个字符在 $alp$ 内，它的最大不相交子禁忌串数的期望。
##### 基础算法
对于一个串，容易发现它的最大不相交子禁忌串数可以通过贪心地从前往后每找到一个禁忌子串就将贡献加一并且以下一个位置从头开始匹配的方式来得到。（可以在稿纸上手模，发现每次数目最大的方案一定会选择右端点最靠左的禁忌子串。）

所以这是一个期望相关的多模式匹配问题，容易想到 AC 自动机上跑 DP,设 $bo$ 数组表示是否作为禁忌串的结尾（可以在建 $fail$ 指针的时候处理出来）,Trie 图上 $y$ 是 $x $的子节点，$dp[i][j]$ 表示串的长度为 $i$ ，目前在 Trie 图上的节点j的期望，下面我先给出动态转移方程再解释：

这是 $$ bo[y] = 0 $$ 的情况：
  $$dp[i][y] \gets \frac{dp[i-1][x]}{alp} $$  

这是 $$ bo[y] = 1 $$ 的情况：
  $$dp[i][1] \gets \frac{dp[i-1][x]+1}{alp} $$
  
第一个方程很好理解，就是子节点不是禁忌串结尾的转移，第二个方程相当于将贡献加一再统计到根节点，因为题目要求不相交子串。

最后统计贡献就在每一次转移第二个方程时将值累加到 $ans$ 里即可。
##### 优化
发现这个dp转移是线性的，要考虑矩阵快速幂。

但是如何构建矩阵，考虑类比邻接矩阵存图时跑矩阵快速幂求两点间规定步数到达的方案数的方式，转移矩阵 $k[a][b]$ 表示存在从 $a$ 到 $b$ 的转移，因为初始矩阵全部为 $0$，所以只再需要一个斜对角线为1的矩阵在快速幂中累乘答案即可。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=100;
int n,len,alp;
string s[10];
#define il inline
int tr[N][28],fail[N],idx=1,ls[5];
bool bo[N];
il void insert(int id){
	int tp=1,g;
	ls[id]=s[id].size();
	for(int i=0;i<ls[id];i++){
		g=s[id][i]-'a';
		if(!tr[tp][g]) tr[tp][g]=++idx;
		tp=tr[tp][g];
	}
	bo[tp]=1; 
}
il void build(){
	queue<int> q;
	int tp;
	for(int i=0;i<26;i++) tr[0][i]=1;//是为了让所有的fail指针指向1 
	q.push(1);
	while(!q.empty()){
		tp=q.front(),q.pop();
		bo[tp]|=bo[fail[tp]];
		for(int i=0;i<alp;i++){
			if(tr[tp][i]){
				fail[tr[tp][i]]=tr[fail[tp]][i];
				q.push(tr[tp][i]);
			}
			else tr[tp][i]=tr[fail[tp]][i]; 
		}
	}
}
long double ans,bet;//走i步停在j节点的期望值 
struct Mat{
	long double a[N][N];
	Mat(){
		memset(a,0,sizeof(a));//清空矩阵 
	}
	il Mat operator*(Mat b){
		Mat c;
		for(int i=1;i<=idx+1;i++){
			for(int j=1;j<=idx+1;j++){
				for(int k=1;k<=idx+1;k++){
					c.a[i][j]+=a[i][k]*b.a[k][j];//把a放在左矩阵的位置 
				}
			}
		}
		return c; 
	}
}k1,k2;
il void init(){
	//转化答案 
	for(int i=1;i<=idx+4;i++) k1.a[i][i] = 1;
	//类似邻接矩阵 此处只表示两个状态的连接 
	for(int i=1;i<=idx;i++){
		for(int j=0;j<alp;j++){
			if(bo[tr[i][j]]){
				k2.a[i][1]+=bet,k2.a[i][idx+1]+=bet;
			}
			else k2.a[i][tr[i][j]]+=bet;//从行转移到列 
		}
	}
	k2.a[idx+1][idx+1]=1; 
}
il void qpow(){
	while(len){
		if(len&1) k1=k1*k2;
		k2=k2*k2;
		len>>=1;
	}
}
int main(){
	ios::sync_with_stdio(false),cin.tie(0);
	cin>>n>>len>>alp;
	bet=1.0/alp;
	for(int i=1;i<=n;i++){
		cin>>s[i];
		insert(i); 
	}
	build();
	init();
	qpow();
	cout<<fixed<<setprecision(10)<< k1.a[1][idx+1];
	return 0;
}
```
