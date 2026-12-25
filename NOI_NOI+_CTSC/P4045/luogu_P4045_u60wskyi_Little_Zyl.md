## 思路
一道典型的 AC 自动机上做状压 DP 的题。

先来考虑如何求方案数：

设 $dp_{i,u,s}$ 表示已构造了 $i$ 位，当前在自动机上的第 $u$ 号位，子串集为 $s$ 的方案数。并设 $v$ 为自动机上节点 $u$ 的子节点，$end_u$ 为该节点所包含的子串集合。于是得到状态转移方程为：
:::align{center}
$dp_{i+1,tr_{u,e},s \vee end_{tr_{u,e}}} \leftarrow  dp_{i,u,s}$
:::

但是我们都知道 DP 只能求出方案数，无法求出具体的方案。但是在**输出格式**中有这样一句话：

> 若这个数字小于等于 $42$ ，则按字典顺序输出所有密码的可能情况，每行一个，否则，只输出满足所有观察条件字符串的总数即可。

若方案数小于等于 $42$ ，深搜就不会超时。所以我们用深搜来求具体方案。

我们进行两次深搜：第一次求一个 $f$ 数组，令 $f_{i,u,s}$ 表示构造出 $i$ 位后，当前在自动机上的第 $u$ 个节点，子串集为 $s$ 时是否可以继续构造下去使得最终可以构造出一个满足题目条件的字符串（和之前的 $dp$ 数组很像）；第二次根据 $f$ 数组来输出所有的具体方案。

## 完整代码
不开`long long`见祖宗。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int SIZ=26;
int getch(char ch){return ch-'a';}
int n,L;long long dp[30][105][1050];
struct ACautomaton{
	int tr[105][SIZ],cnt;
	int kmp[105],end[105];
	void insert(string s,int x){
		int rt=0;
		for(int i=0,ch;i<s.size();i++){
			ch=getch(s[i]);
			if(!tr[rt][ch])tr[rt][ch]=++cnt;
			rt=tr[rt][ch];
		}end[rt]|=(1<<x-1);
	}
	int q[205],h=1,t=1;
	void getkmp(){
		for(int i=0;i<SIZ;i++)
			if(tr[0][i])q[t++]=tr[0][i];
		while(h<t){
			int u=q[h++];
			for(int i=0;i<SIZ;i++){
				int v=tr[u][i];
				if(!v){tr[u][i]=tr[kmp[u]][i],end[tr[u][i]]|=end[tr[kmp[u]][i]];continue;}
				kmp[v]=tr[kmp[u]][i],end[v]|=end[kmp[v]];
				q[t++]=v;
			}
		}
	}
	long long DP(){
		dp[0][0][0]=1;
		for(int i=0;i<L;i++)
			for(int u=0;u<=cnt;u++)
				for(int s=0;s<(1<<n);s++)
					for(int e=0,v;e<SIZ;e++)
						v=tr[u][e],dp[i+1][v][s|end[v]]+=dp[i][u][s];
		long long ans=0;
		for(int u=0;u<=cnt;u++)
			ans+=dp[L][u][(1<<n)-1];
		return ans;
	}
	bool f[30][105][1050],bj[30][105][1050];char c[30];
	bool dfs1(int x,int u,int s){
		if(bj[x][u][s])return f[x][u][s];
		bj[x][u][s]=1;
		if(x==L)return (f[x][u][s]=(s==(1<<n)-1));
		for(int i=0;i<SIZ;i++)
			f[x][u][s]|=dfs1(x+1,tr[u][i],s|end[tr[u][i]]);
		return f[x][u][s];
	}
	void dfs2(int x,int u,int s){
		if(!f[x][u][s])return ;
		if(x==L){
			for(int i=0;i<L;i++)cout<<c[i];
			return void(cout<<"\n");
		}
		for(int i=0;i<SIZ;i++)
			c[x]=i+'a',dfs2(x+1,tr[u][i],s|end[tr[u][i]]);
	}
	void print(){dfs1(0,0,0),dfs2(0,0,0);}
}ac;
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>L>>n;
	string s;
	for(int i=1;i<=n;i++)
		cin>>s,ac.insert(s,i);
	ac.getkmp();
	long long ans=ac.DP();
	cout<<ans<<"\n";
	if(ans<=42)ac.print();
	return 0;
}
```
[AC记录](https://www.luogu.com.cn/record/254137251)
