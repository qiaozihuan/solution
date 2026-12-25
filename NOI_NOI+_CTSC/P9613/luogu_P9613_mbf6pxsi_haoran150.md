多模式串匹配，所以想到 ACAM。那么我们就可以在 ACAM 上进行 dp 了。

具体地，我们定义 $dp_{i,j}$ 表示已经填了 $i$ 个音符，目前在自动机的第 $j$ 个节点上的方案数。注意，那些完整匹配和它的 $fail$ 指针完整匹配的节点不能转移，发现复杂度 $\mathcal O(n\sum L)$。

考虑优化掉 $n$，直接构造转移矩阵，进行矩阵快速幂的操作，可以将复杂度优化到 $\mathcal O((\sum L)^3\log n)$，足以通过。

:::success[参考代码]
```cpp
#define N 505
#define mod 1000000007
#define int long long
int trie_root=0,n,m,trie_cnt=0,id[N];
struct Trie{
	int ch[26];
	bool word;
	int depth,fail;
	int& operator[](int k){
		return ch[k];
	}
}trie[N];
void add_trie(string &s){
	int cur = trie_root;
	for(char i:s){
		int c = i-'a';
		trie[cur][c]?trie[cur][c]:trie[cur][c] = ++trie_cnt;
		trie[trie[cur][c]].depth = trie[cur].depth+1;
		cur = trie[cur][c];
	}
	trie[cur].word = 1;
	return ;
}
bitset<N> vis;
void make_fail(){
	queue<int> q;
	for(int i=0;i<26;++i){
		if(trie[trie_root][i]){
			q.emplace(trie[trie_root][i]);
		}
	}
	while(!q.empty()){
		int now = q.front();
		q.pop();
		for(int i=0;i<26;++i){
			if(trie[now][i]){
				trie[trie[now][i]].fail = trie[trie[now].fail][i];
				if(trie[trie[trie[now][i]].fail].word) trie[trie[now][i]].word = 1;
				q.emplace(trie[now][i]);
			}else{
				trie[now][i] = trie[trie[now].fail][i];
			}
		}
	}
	return ;
}
string s[105];
#define Dot 500
int msize;
struct Matrix{
	int g[Dot+10][Dot+10];
	Matrix(){
		for(int i=0;i<=msize;i++){
			for(int j=0;j<=msize;j++){
				g[i][j]=0;
			}
		}
		return ;
	}
	Matrix(int k){
		for(int i=0;i<=msize;i++){
			for(int j=0;j<=msize;j++){
				g[i][j]=0;
			}
		}
		for(int i=1;i<=msize;++i) g[i][i]=k;
		return ;
	}
	int* operator [](int k){
		return g[k];
	}
	Matrix operator *(Matrix a){
		Matrix res=0;
		for(int k=1;k<=msize;k++){
			for(int i=1;i<=msize;i++){
				for(int j=1;j<=msize;j++){
					res[i][j]+=g[i][k]*a[k][j]%mod;	
				}
			}
		}
		for(int i=1;i<=msize;++i){
			for(int j=1;j<=msize;++j){
				res[i][j]%=mod;
			}
		}
		return res;
	}
}M;
signed main(){
	read(n,m);
	for(int i=1,x;i<=m;++i){
		read(x,s[i]);
		add_trie(s[i]);
	}
	make_fail();
	int cnt = 0;
	for(int i=0;i<=trie_cnt;++i) if(!trie[i].word) id[i] = ++cnt;
	
	msize = cnt;
	for(int i=0;i<=trie_cnt;++i){
		if(trie[i].word) continue;
		for(int ch=0;ch<26;++ch){
			int v = trie[i][ch];
			if(trie[v].word) continue;
			M[id[i]][id[v]]+=1;
			if(M[id[i]][id[v]]>=mod) M[id[i]][id[v]]-=mod;
		}
	}
    M=fpow(M,n);
    int ans = 0;
    for(int j=1;j<=msize;++j){
    	ans+=M[id[0]][j];
    	if(ans>=mod) ans-=mod;
	}
    write(ans);
	return 0;
}
```
:::
