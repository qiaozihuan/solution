## 前言

和 [ P3041 [USACO12JAN] Video Game G ](https://www.luogu.com.cn/problem/P3041) 一样，文本串都需要包含给定的模式串，本题要求计算可能的文本串数量。

## 思路分析

**文本匹配**问题想到 **AC 自动机**，**方案数**统计想到**动态规划**。

设状态 $f_{i,j,p}$ 表示长度为 $i$，位于 Trie 树上节点 $j$，当前包含模式串的压缩的状态为 $p$ 的方案数。

状态转移如下：

```cpp
for (int i = 1; i <= m; i++) { // 当前长度
    for (int j = 0; j <= cnt; j++) { // Trie 节点
        for (int s = 0; s < (1 << n); s++) { // 已有状态
            for (int k = 0; k < 26; k++) { // 下一个字符
                int y = a[j].node[k]; // 下一个节点
                
                if (a[y].end.count() == 0) { // 下一个节点没有模式串结尾
                    f[i][y][s] += f[i - 1][j][s];
                } else { // 下一个节点是模式串结尾
                    int ns = s | a[y].end.to_ulong(); // 更新状态
                    f[i][y][ns] += f[i - 1][j][s];
                }
            }
        }
    }
}
```

求出总方案数后，若答案不超过 $42$，还需要输出所有可能的文本串。可以通过 DFS 实现，先预处理每个状态是否可达，再搜索沿可达路径输出具体字符串。

**注意事项**：
1. 注意使用 long long 类型。

2. AC 自动机中节点结尾状态需要从 fail 指针转移而来。

3. 状态转移时要考虑所有可能的字符转移。

## 代码
```cpp
#include<bits/stdc++.h>
#define ll long long
#define int ll
using namespace std;
const int N=1e3+10;

char str[100];
int cnt;

struct ss{
	int fail;
	int node[28];
	bitset<10> end;
}a[N]; 

void build(char *s,int id){
	int now=0;
	for(int i=0;i<strlen(s);i++){
		int c=s[i]-'a';
		if(a[now].node[c]==0){
			a[now].node[c]=++cnt;
		}
		now=a[now].node[c];
	}
	a[now].end|=(1<<(id-1));
}

void get_fail(){
	queue<int> q;
	for(int i=0;i<26;i++){
		if(a[0].node[i]!=0){
			a[a[0].node[i]].fail=0;
			q.push(a[0].node[i]);
		}
	}
	
	while(!q.empty()){
		int x=q.front();
		q.pop();
		
		a[x].end|=a[a[x].fail].end;//注意转移过来！
		
		for(int i=0;i<26;i++){
			if(a[x].node[i]){
				a[a[x].node[i]].fail=a[a[x].fail].node[i];
				q.push(a[x].node[i]); 
			}	
			else{
				a[x].node[i]=a[a[x].fail].node[i]; 
			}
		}
	}
}
ll ans=0;

int n,m;

bool vis[50][300][1025];
int g[50][300][1025];

bool dfs(int x,int k,int p){//预处理
	if(vis[x][k][p]) return g[x][k][p];
	vis[x][k][p]=1;
	if(x==m){
		return g[x][k][p]=(p==(1<<n)-1);
	}
	for(int j=0;j<26;j++){
		int y=a[k].node[j];
		int p_=p;
		for(int i=0;i<=9;i++){
			if(a[y].end[i]==1){
				p_|=(1<<i);
			}
		}
		g[x][k][p]|=dfs(x+1,y,p_);
	}
	return g[x][k][p];
}

char c[50];

void dfs2(int x,int k,int p){//正式找
	if(x==m){
		for(int i=0;i<=m-1;i++){
			cout<<c[i];
		}
		cout<<"\n";
		return;
	}
	for(int j=0;j<26;j++){
		int y=a[k].node[j];
		int p_=p;
		for(int i=0;i<=9;i++){
			if(a[y].end[i]==1){
				p_|=(1<<i);
			}
		}
		if(g[x+1][y][p_]){
			c[x]=char(j+'a');
			dfs2(x+1,y,p_);	
		}
	}
}

int f[50][300][1026];

void query(){
	f[0][0][0]=1;
	for(int i=1;i<=m;i++){
		for(int j=0;j<=cnt;j++){
			for(int p=0;p<(1<<n);p++){
				for(int k=0;k<26;k++){
					int y=a[j].node[k];
					
					if(a[y].end.count()==0){
						f[i][y][p]+=f[i-1][j][p];
					}
					else{
						int p_=p|a[y].end.to_ulong();
						f[i][y][p_]+=f[i-1][j][p];
					}
				}	
			}
		}
	}
	
	
	for(int i=0;i<=cnt;i++){
		int g=(1<<n)-1;
		ans+=f[m][i][g];
	}
	cout<<ans<<"\n";
	
	if(ans<=42){
		dfs(0,0,0);
		dfs2(0,0,0);
	}
}

void solve(){
	cin>>m>>n;
	for(int i=1;i<=n;i++){
		cin>>str;
		build(str,i);
	}
	
	get_fail();
	
	query();
}


signed main(){
    ios::sync_with_stdio(0);
    cin.tie(nullptr);   
	solve();
    return 0;
}
```
