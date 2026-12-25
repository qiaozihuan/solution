由于 $k$ 很小，所以说考虑把 $k$ 压到状态里。

设 $f_{i,a_7,a_6,a_5,a_4,a_3,a_2,a_1}$ 表示前 $i$ 列，并且当前搜索区域的第 $j$ 条对角线上的矿产资源有 $a_j$ 个的方案数。为什么这样设状态呢？因为这样只要知道第 $i$ 列上的矿物分部状态就可以直接转移了。

具体地，枚举 $p_j$ 表示第 $i$ 列第 $j$ 行是否有矿物，$1$ 代表有，设 $c_l = a_l-p_l,s=\sum\limits_{l \ge 2} c_l$，那么有转移 $f_{i-1,b_{i-1}-s,c_7,c_6,c_5,c_4,c_3,c_2} \to f_{i,a_7,a_6,a_5,a_4,a_3,a_2,a_1}$。

初始值 $f_{0,0,0,0,0,0,0,0}=1$，然后这题就做完了，复杂度 $\mathcal O(nk k! 2^k)$。

我代码写的很屎，而且是记忆化搜索，最好不要参考我的代码。

最后推荐一道差不多的题目：[10099 [ROIR 2023] 美丽序列 (Day 2)](https://www.luogu.com.cn/problem/P10099)。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=205,mod=1e9+7;
int n,m,b[N],p[10],f[N][8][7][6][5][4][3][2],ans;
void add(int &x,int v){
	x+=v;
	if(x>=mod) x-=mod;
}
int dfs(int x,int a7,int a6,int a5,int a4,int a3,int a2,int a1){
	if(a7<0||a6<0||a5<0||a4<0||a3<0||a2<0||a1<0) return 0;
	if(a7>7||a6>6||a5>5||a4>4||a3>3||a2>2||a1>1) return 0;
	if(a7>x||a6>x||a5>x||a4>x||a3>x||a2>x||a1>x) return 0;
	if(a1+a2+a3+a4+a5+a6+a7!=b[x]) return 0;
	if(!x) return 1;
	if(~f[x][a7][a6][a5][a4][a3][a2][a1]) return f[x][a7][a6][a5][a4][a3][a2][a1];
	int ans=0,a[10]={};
	for(int i=0;i<(1<<m);i++){
		int sum=a2+a3+a4+a5+a6+a7;
		for(int j=1;j<=m;j++) a[j]=!!(i&(1<<(j-1))),sum-=a[j];
		if(m==7) add(ans,dfs(x-1,b[x-1]-sum,a7-a[7],a6-a[6],a5-a[5],a4-a[4],a3-a[3],a2-a[2]));
		else if(m==6) add(ans,dfs(x-1,0,b[x-1]-sum,a6-a[6],a5-a[5],a4-a[4],a3-a[3],a2-a[2]));
		else if(m==5) add(ans,dfs(x-1,0,0,b[x-1]-sum,a5-a[5],a4-a[4],a3-a[3],a2-a[2]));
		else if(m==4) add(ans,dfs(x-1,0,0,0,b[x-1]-sum,a4-a[4],a3-a[3],a2-a[2]));
		else if(m==3) add(ans,dfs(x-1,0,0,0,0,b[x-1]-sum,a3-a[3],a2-a[2]));
		else if(m==2) add(ans,dfs(x-1,0,0,0,0,0,b[x-1]-sum,a2-a[2]));
		else add(ans,dfs(x-1,0,0,0,0,0,0,b[x-1]-sum));
	}
	return f[x][a7][a6][a5][a4][a3][a2][a1]=ans;
}
void calc(int x){
	if(x==8){
		int sum=0;
		for(int i=1;i<=7;i++) sum+=p[i];
		if(sum!=b[n]) return;
		add(ans,dfs(n,p[7],p[6],p[5],p[4],p[3],p[2],p[1]));
		return;
	}
	if(x>m) p[x]=0,calc(x+1);
	else
		for(int i=0;i<=x;i++){
			p[x]=i;
			calc(x+1);
		}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>b[i];
	memset(f,-1,sizeof(f));
	calc(1);
	cout<<ans<<'\n';
	return 0;
}
