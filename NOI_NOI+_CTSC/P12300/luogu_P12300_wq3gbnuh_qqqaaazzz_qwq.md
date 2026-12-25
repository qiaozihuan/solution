怎么没有题解（雾

第一想法是暴搜，但是玩了玩第一个样例发现状态数量并不少。

进一步的，一旦所有方块都蜷缩在一个角落里之后，**我们的操作序列几乎就固定了**，即重复执行“上左下右”的一个轮换。不难发现如果我们不这么做是没有意义的，要么重蹈覆辙，要么毫无作用。

![](https://cdn.luogu.com.cn/upload/image_hosting/q9l2gsa2.png)

发现做完一个循环之后，方块的“整体样子”是没有变的，不过具体到每个位置颜色当然发生了变化。**这不就是一个置换吗！** 所以说我们的问题就改成了求一个字符串能不能通过置换变成另一个字符串。令我们的**置换次数**为 $S$，那么对于每个置换环单独考虑，发现可以求出来两个系数 $x_i$ 和 $y_i$，表示 $S$ 满足条件当且仅当 $S \bmod x_i = y_i$。

这个东西我们直接对 $x_i$ 质因数分解成好多个 $x'_i$ 和 $y'_i$，那么在新的问题里每个 $x'_i$ 都形如 $p^k$。不同的 $p$ 之间互不影响，所以单独判断每个 $p$ 是否满足条件就行了。

还有一个问题：怎么让所有的方块都蜷缩到角落里？

其实你只需要随便做 $2$ 次操作就可以让所有方块蜷缩到角落里了。但是这个时候可能方块的样子和你想要的样子不一样，所以你最多需要暴力做 $4$ 次操作。

那么这道题目就被我们解决了。时间复杂度 $\Theta(2^4nm)$，带上超大常数。

```cpp
#include <bits/stdc++.h>
#define int long long
#define FAST ios::sync_with_stdio(0);cin.tie(0);cout.tie(0)
using namespace std;
/*
by qqqaaazzz

倾斜方块

  0
3    1
  2 
*/
int n,m;

struct Node{
	int g[610][610];
};
Node st,ed;

void play(Node &my,int op){
	if(op==0){
		for (int j=1;j<=m;j++){
			int qaq = 0;
			for (int i=1;i<=n;i++){
				if(my.g[i][j]) swap(my.g[++qaq][j],my.g[i][j]);
			}
		}
	}
	else if(op==1){
		for (int i=1;i<=n;i++){
			int qaq = m;
			for (int j=m;j>=1;j--){
				if(my.g[i][j]) swap(my.g[i][qaq--],my.g[i][j]);
			}
		}
	}
	else if(op==2){
		for (int j=1;j<=m;j++){
			int qaq = n;
			for (int i=n;i>=1;i--){
				if(my.g[i][j]) swap(my.g[qaq--][j],my.g[i][j]);
			}
		}
	}
	else{
		for (int i=1;i<=n;i++){
			int qaq = 0;
			for (int j=1;j<=m;j++){
				if(my.g[i][j]) swap(my.g[i][++qaq],my.g[i][j]);
			}
		}
	}
}
void judge(Node qaq){
	for (int i=1;i<=n;i++){
		for (int j=1;j<=m;j++){
			if(qaq.g[i][j]!=ed.g[i][j]) return;
		}
	}
	cout << "yes\n";
	exit(0);
}
bool weak_judge(Node qaq,Node ano){
	for (int i=1;i<=n;i++){
		for (int j=1;j<=m;j++){
			if((!!qaq.g[i][j])!=(!!ano.g[i][j])) return 0;
		}
	}
	return 1;
}
int S[500010],T[500010];
int to[500010];//抽象成最终模型 
int NS[500010];
bool vis[500010];
int SS[500010],TT[500010];
int nxt[500010];
pair<int,int> all[500010];
vector<pair<int,int> > r[500010];//质因子 
pair<int,int> qaq[500010];

bool final(int CC){
	//检查 all 是否满足条件 
	for (int i=1;i<=n*m;i++) qaq[i] = {-1,-1};
	for (int i=1;i<=CC;i++){
		for (auto j : r[all[i].first]){
			if(j.second>qaq[j.first].first){
				qaq[j.first] = {j.second,all[i].second};
			}
		}
	}
	for (int i=1;i<=CC;i++){
		for (auto j : r[all[i].first]){
			if(qaq[j.first].second%j.second!=all[i].second%j.second) return 0;
		}
	}
	return 1;
}

void trade(int n){
	for (int i=1;i<=n;i++){
		 vis[i] = 0;
	}
	int CC = 0;
	
	for (int i=1;i<=n;i++){
		if(vis[i]==0){
			int cur = i,cnt = 0;
			while(1){
				++cnt;
				nxt[cnt] = 0;
				SS[cnt] = S[cur];
				TT[cnt] = T[cur];
				vis[cur] = 1;
				cur = to[cur];
				if(cur==i) break;
			}
			for (int i=1;i<=cnt;i++) TT[cnt+i] = TT[i];
			for (int i=2,j=0;i<=cnt;i++){
				while(j&&SS[i]!=SS[j+1]) j = nxt[j];
				if(SS[i]==SS[j+1]) ++j;
				nxt[i] = j;
			}
			int lst = -1,G = cnt;
			for (int i=1,j=0;i<=2*cnt;i++){
				while(j&&TT[i]!=SS[j+1]) j = nxt[j];
				if(TT[i]==SS[j+1]) ++j;
				if(j==cnt){
					if(lst==-1) lst = i-cnt;
					else{
						G = (i-cnt)-lst;
						break;
					}
					j = nxt[j];
				}
			}
			if(lst==-1) return;
			all[++CC] = {G,lst};
		}
	}
	if(final(CC)){
		cout << "yes\n";
		exit(0);
	}
}

void check(Node my){
	//检查 my 的所有轮换 
	//上左下右的 8 种轮换（正着和倒着）全试一遍（因为作者不想写分讨） 
	Node chou;
	int idx = 0;
	for (int i=1;i<=n;i++){
		for (int j=1;j<=m;j++){
			if(my.g[i][j]){
				chou.g[i][j] = ++idx;
				S[idx] = my.g[i][j];
				T[idx] = ed.g[i][j];
			}
			else chou.g[i][j] = 0;
		}
	}
	for (int i=0;i<4;i++){
		Node tuu = chou;
		play(tuu,i);play(tuu,(i+1)%4);play(tuu,(i+2)%4);play(tuu,(i+3)%4);
		if(!weak_judge(tuu,chou)) continue;
		for (int x=1;x<=n;x++){
			for (int y=1;y<=m;y++){
				if(tuu.g[x][y]) to[tuu.g[x][y]] = chou.g[x][y];
			}
		}
		trade(idx);
	}
	for (int i=0;i<4;i++){
		Node tuu = chou;
		play(tuu,i);play(tuu,(i+3)%4);play(tuu,(i+2)%4);play(tuu,(i+1)%4);
		if(!weak_judge(tuu,chou)) continue;
		for (int x=1;x<=n;x++){
			for (int y=1;y<=m;y++){
				if(tuu.g[x][y]) to[tuu.g[x][y]] = chou.g[x][y];
			}
		}
		trade(idx);
	}
}

void dfs(Node my,int st){
	judge(my);
	if(weak_judge(my,ed)) check(my);
	
	if(st==4) return;
	for (int i=0;i<4;i++){
		Node nxt = my;
		play(nxt,i);
		if(weak_judge(my,nxt)) continue;
		dfs(nxt,st+1);
	}
}

signed main()
{
	for (int i=2;i<=500000;i++){
		if(r[i].size()==0){
			int cur = i;
			while(cur<=500000){
				for (int j=1;j*cur<=500000;j++){
					if(cur==i) r[j*cur].push_back({i,i});
					else r[j*cur][r[j*cur].size()-1].second *= i;
				}
				cur *= i;
			}
		}
	}
	cin >> n >> m;
	for (int i=1;i<=n;i++){
		for (int j=1;j<=m;j++){
			char x;
			cin >> x;
			st.g[i][j] = (x=='.'? 0:x-'a'+1);
		}
	}
	for (int i=1;i<=n;i++){
		for (int j=1;j<=m;j++){
			char x;
			cin >> x;
			ed.g[i][j] = (x=='.'? 0:x-'a'+1);
		} 
	}
	dfs(st,0);
	cout << "no\n";
	return 0;
}
```
