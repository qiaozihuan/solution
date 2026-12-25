提供一种好写好调的小清新做法。

标签：分块，哈希。

以下视 $\sum k$ 与 $n$ 同阶。

### 预处理部分
首先我们发现匹配成功只需要满足一段前缀就行了，所以只需要前缀部分 $k$ 个字符重合即可，所以我们只需匹配前 $k$ 个字符即可。

然后我们注意到 $\sum k\le 2\times 10^5$，于是根据经典结论，所有 $k$ 组成的集合的大小量级是 $O(\sqrt n )$ 的。

于是我们考虑离线所有 $k$。然后我们对字符串序列 $s_i$ 进行分块，对于每个块，维护所有长度的 $k$ 的哈希值。

比如一个字符串 $s_i$ 它的长度是 $len$，那么我就要枚举所有 $k\le len$，并把这个串对应长度的哈希值存到哈希表里。注意这里的 $k$ 已经经过去重。


::::info[复杂度分析]
这部分的时间复杂度应该是 $O(n \sqrt n)$ 的，实际远远达不到。原因很简单，首先你 $n$ 大了那 $k_i$ 集合大小就小了，否则你 $k_i$ 集合大了 $n$ 就变小了。 

至于空间复杂度，对于一个块里，每个串最多产生 $O(\sqrt n)$ 次贡献，则空间复杂度为 $O(n\log n)$。

有个 $\log$ 是因为使用了 `map` 实现。至于时间复杂度为什么不会多一个 $\log$ 下文会讲。
::::

### 修改操作

发现操作一是交换两个串，但是不影响它的字符。如果两个串在同一个块里，那么对于同一个块里哈希值的贡献不发生改变，那么我们把两个串的位置交换一下就行了，用一个数组即可简单实现。

否则我们枚举所有去重过的 $k$，然后找到最大的 $k_i\le len$，减掉这个串对于所有 $k_1$ 到 $k_i$ 的哈希值在这个块里的贡献，然后加到另一个块里去即可。

::::info[复杂度分析]
首先前文提及 $k$ 集合大小为 $O(n\sqrt n)$ 量级，故单次修改为 $O(\sqrt n)$。
::::

### 查询操作

查询操作查询的是一个区间，这时候我们前面的分块就派上用场了。

首先我们处理出给出来的串 $t_i$ 的前 $k$ 个字符的哈希值 $hs$，然后根据套路散块暴力整块直接查询。

具体地，对于散块，我们枚举每个串前 $k$ 位的哈希值并判断是否与 $hs$ 相等即可。

对于整块，我们直接在每个块里的哈希表里找 $hs$ 的出现次数并把它累加进答案。

::::info[复杂度分析]
散块查询为 $O(\sqrt n)$，整块查询也为 $O(\sqrt n)$，总复杂度 $O(q\sqrt n)$。
::::

上述的哈希表作者使用了 `map` 实现，按理来说应该会多一个 $\log$，但是由于 `map` 它的效率是和内部键值对数量有关的，也就是说你存的越少跑的越快，所以可以看成大常数 $O(1)$。

然后有一些最优性剪枝，比如什么先判断块内是否存在比 $k$ 大的串再加，判断哈希值是否存在再加。

总时间复杂度 $O(n\sqrt n+q\sqrt n)$，最大点好像只有 $598ms$。

::::info[参考代码]
```
#include<bits/stdc++.h>
using namespace std;
#define ull unsigned long long
const ull base=1331;
const int N=2e5+10,M=450;
int n,m,b[N];//每个块内元素长度集合
ull p[N];
struct node{
	int op,k,l,r,len;
	string s;
}q[N];
vector<ull> h[N];
vector<int> vec;//所有k值的集合 
string t;
int cnt[N]; 
bool vis[M][N];//在这个块内是否存在某个长度的前缀
map<ull,int> mp[M];//每个块内的hash值 
inline ull gethash(int l,int r,int id){
	return h[id][r]-h[id][l-1]*p[r-l+1];
}
int now[N];//某个位置i上现在的字符串是原先的哪个
inline void SWAP(int x,int y){
	int px=now[x],py=now[y];
	swap(now[x],now[y]);
	int bx=b[x],by=b[y];
	if(bx==by)return;
	int lenx=h[px].size()-1,leny=h[py].size()-1;
	int posx=upper_bound(vec.begin(),vec.end(),lenx)-vec.begin()-1;
	int posy=upper_bound(vec.begin(),vec.end(),leny)-vec.begin()-1;
	if(posx>=0){
		for(int j=0;j<=posx;j++){
			mp[bx][gethash(1,vec[j],px)]--;
			mp[by][gethash(1,vec[j],px)]++;
		}
	}
	if(posy>=0){
		for(int j=0;j<=posy;j++){
			mp[by][gethash(1,vec[j],py)]--;
			mp[bx][gethash(1,vec[j],py)]++;
		}
	}
}
int ask(int l,int r,ull hs,int k){
	int res=0;
	if(b[l]==b[r]){
		for(int i=l;i<=r;i++){
			if(h[now[i]].size()-1<k)continue;
			res+=(gethash(1,k,now[i])==hs);
		}
		return res;
	}
	for(int i=l;b[i]==b[l];i++){
		if(h[now[i]].size()-1<k)continue;
		res+=(gethash(1,k,now[i])==hs);
	}
	for(int i=b[l]+1;i<=b[r]-1;i++){
		if(mp[i].count(hs))res+=mp[i][hs];
	}
	for(int i=r;b[i]==b[r];i--){
		if(h[now[i]].size()-1<k)continue;
		res+=(gethash(1,k,now[i])==hs);
	}
	return res;
}
inline void solve(int id){
	ull hs=0;
	for(int j=0;j<q[id].k;j++)hs=hs*base+(q[id].s[j]-'a'+1);
	int l=q[id].l,r=q[id].r;
	cout<<ask(l,r,hs,q[id].k)<<"\n";
} 
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	p[0]=1;
	for(int i=1;i<=N-10;i++)p[i]=p[i-1]*base;
	for(int i=1,len;i<=n;i++){
		b[i]=(i-1)/M+1;
		cin>>t;
		len=t.size();
		h[i].push_back(0);
		for(int j=1;j<=len;j++){
			h[i].push_back(0);
			h[i][j]=h[i][j-1]*base+(t[j-1]-'a'+1);
		}
		now[i]=i;
	}
	for(int i=1;i<=m;i++){
		cin>>q[i].op;
		if(q[i].op==1)cin>>q[i].l>>q[i].r;//交换 
		else{
			cin>>q[i].s>>q[i].k>>q[i].l>>q[i].r;
			q[i].len=q[i].s.size();
			if(q[i].k>q[i].len)continue;
			cnt[q[i].k]++;
			if(cnt[q[i].k]==1)vec.push_back(q[i].k);
		}
	}
	sort(vec.begin(),vec.end());//k是根号级别的 
	for(int i=1;i<=(n+M-1)/M;i++){
		for(int j=(i-1)*M+1;j<=min(n,i*M);j++){
			int id=now[j];
			int pos=upper_bound(vec.begin(),vec.end(),(int)h[id].size()-1)-vec.begin()-1;
			if(pos<0)continue;
			for(int x=0;x<=pos;x++)mp[i][gethash(1,vec[x],id)]++;
		}
	}
	for(int i=1;i<=m;i++){
		if(q[i].op==1)SWAP(q[i].l,q[i].r);
		else{
			if(q[i].len<q[i].k){
				cout<<"0\n";
				continue;
			}
			solve(i);
		}
	}
	return 0;
}
```

::::
