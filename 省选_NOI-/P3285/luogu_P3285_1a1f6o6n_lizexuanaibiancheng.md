想出了一种不同寻常的做法：

维护三棵平衡树，其中两棵维护已经明确被挪动到前 / 后的数，另一棵维护从中间区域明确挪走的数（可以理解为另外两棵树合起来）。明确挪动到前 / 后的数在树上按照顺序排序，从中间挪动走的数在树上按照值的大小排序。

我们首先不在树内改变编号，仍然记录的是 $[1 \dots n]$ 的值，在树外面对于编号特判（具体看代码中 ```Mp``` 与 ```Pm``` 的实现）。对于每一次询问位置求编号，询问编号求位置时，分情况讨论：

+ 在前面 / 后面，不用多说，平衡树模版。但是注意，根据编号求位置时需要先用一个 ```map``` 存储编号对应的树上节点，这样才能很快速的找到这个点。

+ 在中间：由于中间是存储被挪走的数，所以我们要用到一些类似于“逆推”的思想。询问位置求编号时，我们从根出发，如果答案在当前点左子树的“空隙”内，往左走，否则往右。维护在找答案的过程中左侧的点数，代表被删掉的个数。答案为左侧个数**加**要查询的位置（具体看 ```unfind``` 函数）；询问编号求位置时，先找到这个点如果该加入，应该加入哪里，然后也是维护左侧的点数，答案为要查询的编号**减**左侧个数（具体看 ```unget_k``` 函数）。

上代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 2e8+10,M = 2e5+10;
int n,m;
unordered_map<int,int>Mp,Pm;// Mp[现在编号]=原来编号,Pm[原来编号]=现在编号 
unordered_map<int,bool>Front,Back;
struct Splay{
	int siz[M],ch[M][2],fa[M],len,num[M],root;
	unordered_map<int,int>mp;
	inline void pushup(int u){
		siz[u] = siz[ch[u][0]] + 1 + siz[ch[u][1]];
	}inline int newnode(int val){
		num[++len] = val;
		mp[val] = len;
		siz[len] = 1;ch[len][0] = ch[len][1] = fa[len] = 0;
		return len;
	}inline bool chk(int u){
		return (ch[fa[u]][1] == u);
	}inline void rotate(int u){
		int v = fa[u],w = fa[v];bool k = chk(u);
		fa[u] = w;
		if(w) ch[w][chk(v)] = u;
		if(ch[u][k^1]) fa[ch[u][k^1]] = v;
		ch[v][k] = ch[u][k^1];
		fa[v] = u;
		ch[u][k^1] = v;
		pushup(v);pushup(u);
	}inline void splay(int u,int x = 0){
		if(u == 0) return;
		for(int v = fa[u];(v = fa[u]) != x;rotate(u)){
			if(fa[v] != x) rotate(chk(u) == chk(v) ? v : u);
		}if(x == 0) root = u;
	}inline int get_k(int u,int k){
		if(siz[ch[u][0]]+1 == k) return u;
		if(siz[ch[u][0]]+1 > k) return get_k(ch[u][0],k);
		if(siz[ch[u][0]]+1 < k) return get_k(ch[u][1],k-siz[ch[u][0]]-1);
		return -1;
	}inline void insert_Hutao(int u,bool k){
		if(len == 1){
			root = u;
			return;
		}int x = root,y = 0;
		for(;x;y = x,x = ch[x][k]);
		fa[u] = y;ch[y][k] = u;
		splay(u);
	}inline void insert_Furina(int u){
		if(len == 1){
			root = u;
			return;
		}int x = root,y = 0;bool k = 0;
		for(;x;){
			y = x;
			if(num[u] <= num[x]) x = ch[x][0],k = 0;
			else x = ch[x][1],k = 1;
		}ch[y][k] = u;
		fa[u] = y;
		splay(u);
	}inline int unfind(int k){//返回在1~n中删除splay中节点后第k个是多少
		int x = root,y = 0,L = 0;
		for(;x;){
			y = x;
			if(num[x]-1-siz[ch[x][0]]-L >= k) x = ch[x][0];
			else L += siz[ch[x][0]]+1,x = ch[x][1];
		}splay(y);
		return k+L;
	}inline int unget_k(int p){//返回在1~n中删除splay中节点后p是第几个 
		int x = root,y = 0,L = 0;
		for(;x;){
			y = x;
			if(p <= num[x]) x = ch[x][0];
			else L += siz[ch[x][0]]+1,x = ch[x][1];
		}splay(y);
		return p-L;
	}inline int rank(int u){
		splay(u);
		return siz[ch[u][0]]+1;
	}inline int split(int l){
		int u = mp[l],rnk = rank(u);
		int L = 0,R = 0;
		if(rnk != 1) L = get_k(root,rnk-1),splay(L);
		if(rnk != siz[root]) R = get_k(root,rnk+1),splay(R);
		splay(L),splay(R,L);
		int v;
		if(R) v = ch[R][0],ch[R][0] = 0;
		else v = ch[L][1],ch[L][1] = 0;
		fa[v] = 0;
		if(R) pushup(R);
		if(L) pushup(L);
		return v;
	}
	
}Hutao[2],Furina;//不要太在意变量名,Hutao 维护前/后,Furina 维护中间部分
inline int get_Mp(int a){
	if(Mp.count(a)) return Mp[a];
	else return a;
}inline int get_Pm(int a){
	if(Pm.count(a)) return Pm[a];
	else return a;
}signed main(){
	ios_base::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin >> n >> m;
	for(int i = 1,a = 0,op,x,y;i <= m;++i){
		cin >> op >> x;
		x -= a;
		if(op == 1){
			cin >> y;
			y -= a;
			int yuanshen = get_Mp(x);//原批的代码，这辈子就这样了
			if(Mp.count(x)) Mp.erase(x);
			Mp[y] = yuanshen;
			Pm[yuanshen] = y;
			x = Mp[y];
			if(Front.count(x)){
				cout << (a = Hutao[0].rank(Hutao[0].mp[x])) << "\n";
			}else if(Back.count(x)){
				cout << (a = (n-Hutao[1].siz[Hutao[1].root]+Hutao[1].rank(Hutao[1].mp[x]))) << "\n";
			}else{
				cout << (a = (Hutao[0].siz[Hutao[0].root]+Furina.unget_k(x))) << "\n";
			}
		}else if(op == 2){
			x = get_Mp(x);
			if(Front.count(x)){
				cout << (a = Hutao[0].rank(Hutao[0].mp[x])) << "\n";
				int v = Hutao[0].split(x);
				Hutao[0].insert_Hutao(v,0);
			}else if(Back.count(x)){
				cout << (a = (n-Hutao[1].siz[Hutao[1].root]+Hutao[1].rank(Hutao[1].mp[x]))) << "\n";
				Back.erase(x);
				Hutao[1].split(x);
				Hutao[0].insert_Hutao(Hutao[0].newnode(x),0);
				Front[x] = 1;
			}else{
				cout << (a = (Hutao[0].siz[Hutao[0].root]+Furina.unget_k(x))) << "\n";
				Hutao[0].insert_Hutao(Hutao[0].newnode(x),0);
				Furina.insert_Furina(Furina.newnode(x));
				Front[x] = 1;				
			}
		}else if(op == 3){
			x = get_Mp(x);
			if(Front.count(x)){
				cout << (a = Hutao[0].rank(Hutao[0].mp[x])) << "\n";
				Front.erase(x);
				Hutao[0].split(x);
				Hutao[1].insert_Hutao(Hutao[1].newnode(x),1);
				Back[x] = 1;
			}else if(Back.count(x)){
				cout << (a = (n-Hutao[1].siz[Hutao[1].root]+Hutao[1].rank(Hutao[1].mp[x]))) << "\n";
				int v = Hutao[1].split(x);
				Hutao[1].insert_Hutao(v,1);
			}else{
				cout << (a = (Hutao[0].siz[Hutao[0].root]+Furina.unget_k(x))) << "\n";
				Hutao[1].insert_Hutao(Hutao[1].newnode(x),1);
				Furina.insert_Furina(Furina.newnode(x));
				Back[x] = 1;				
			}
		}else if(op == 4){
			if(x <= Hutao[0].siz[Hutao[0].root]){
				int v = Hutao[0].get_k(Hutao[0].root,x);
				cout << (a = get_Pm(Hutao[0].num[v])) << "\n";
				Hutao[0].splay(v);
			}else if(n-Hutao[1].siz[Hutao[1].root]+1 <= x){
				int v = Hutao[1].get_k(Hutao[1].root,x-(n-Hutao[1].siz[Hutao[1].root]));
				cout << (a = get_Pm(Hutao[1].num[v])) << "\n";
				Hutao[1].splay(v);
			}else{
				int v = Furina.unfind(x-Hutao[0].siz[Hutao[0].root]);
				cout << (a = get_Pm(v)) << "\n";
			}
		}
	}
	return 0;
}
```

码风巨丑，不喜勿喷。
