这题其实没什么好说的，是一道比较板子的 AC 自动机上 dp 题。

这题由于是 AC 自动机上 dp，所以可以考虑按照长度和位置来进行记录，dp 的状态存储有多少种方案，这样可以进行转移，得出有多少种可行方案

注意到，我们可以记录哪几种情况是合法的，然后由于 AC 自动机认子不认父，所以我们可以记录出队列的顺序，然后存成一个栈，接着反向更新能否到达合法构造的数组。然后，我们如果发现 $ans\le42$，那在 AC 自动机上按字典序跑一遍 dfs 然后输出即可。

接下来，上代码！

::::info[CODE]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int L=210;
int l,n;
long long ans=0;
struct DATA {
	int w,len,has;
};
struct trie {
	int son[L][26],fail[L],val[L],cnt;
	long long dp[L][1<<11][42],ok[L][1<<11][42];
	void insert(string s,int tme) {
		int u=0;
		for(int i=0;i<s.size();i++) {
			if(son[u][s[i]-'a']==0)son[u][s[i]-'a']=++cnt;
			u=son[u][s[i]-'a'];
		}
		val[u]=1<<(tme-1);
		return;
	}
	void get_fail() {
		int	que[L],h=1,d=0;
		for(int i=0;i<26;i++) {
			if(son[0][i]!=0) {
				fail[son[0][i]]=0;
				que[++d]=son[0][i];
			}
			else
			son[0][i]=0;
		}
		while(h<=d) {
			int u=que[h];
			h++;
			for(int i=0;i<26;i++) {
				if(son[u][i]) {
					fail[son[u][i]]=son[fail[u]][i];
					que[++d]=son[u][i];
				}
				else
				son[u][i]=son[fail[u]][i];
			}
		}
		for(int i=1;i<=d;i++)val[que[i]]|=val[fail[que[i]]];
	}
	void solve() {
		queue<DATA>q;
		stack<DATA>st;
		q.push(DATA{0,0,0});
		dp[0][0][0]=1;
		while(!q.empty()) {
			DATA u=q.front();
			st.push(u);
			q.pop();
			if(u.len==l) {
				if(u.has==(1<<n)-1) {
					ans+=dp[u.w][u.has][u.len];
					ok[u.w][u.has][u.len]=1;
				}
				continue;
			}
			for(int i=0;i<26;i++) {
				DATA in=u;
				in.w=son[in.w][i];
				in.has|=val[in.w];
				in.len++;
				if(dp[in.w][in.has][in.len]==0)
				q.push(in);
				dp[in.w][in.has][in.len]+=dp[u.w][u.has][u.len];
			}
		}
		while(!st.empty()) {
			DATA u=st.top();
			st.pop();
			if(ok[u.w][u.has][u.len])continue;
			for(int i=0;i<26;i++) {
				DATA in;
				in=u;
				in.w=son[in.w][i];
				in.has|=val[in.w];
				in.len++;
				if(ok[in.w][in.has][in.len])ok[u.w][u.has][u.len]=1;
			}
		}
	}
	void dfs(DATA u,string s) {
		if(u.len==l) {
			cout<<s<<endl;
			return;
		}
		for(int i=0;i<26;i++) {
			DATA in;
			in=u;
			in.w=son[in.w][i];
			in.has|=val[in.w];
			in.len++;
			if(!ok[in.w][in.has][in.len])continue;
			dfs(in,s+char(i+'a'));
		}
	}
}AC;
int main() {
	cin>>l>>n;
	for(int i=1;i<=n;i++) {
		string s;
		cin>>s;
		AC.insert(s,i);
	}
	AC.get_fail();
	AC.solve();
	cout<<ans<<endl;
	if(ans<=42)
	AC.dfs({0,0,0},"");
	return 0;
}
```
::::
