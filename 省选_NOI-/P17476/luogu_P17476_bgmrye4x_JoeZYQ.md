重现赛 rk 2&赛时首 A 来水一篇。

其实我觉得这题很唐吧，为什么这么少人做（
### 题意简述
先给你一个 trie 树。

然后给你一个串 $S$，并给出 $q$ 次询问。

每次询问这个串的子串 $S[l,r]$，要求模拟这个串在 trie 树上从根匹配的过程，求出失配的总次数以及最后匹配成功的节点编号。

其中这个过程有点特殊：
- 依次考虑子串中的每个字符；
- 如果当前节点存在对应字符的出边，就沿边走；
- 如果不存在，跳过这个字符，并回到根节点；
- 然后继续考虑下一个字符。
### 思路分析
我们发现失配之后可以直接跳过一段区间，于是我们考虑定义 $f_i$ 表示以 $i+1$ 字符开头的子串在 trie 树上第一个失配的位置（这个定义为 $i+1$ 是更方便后面的跳跃）。

然后考虑怎么求 $f_i$，我们先对 trie 进行预处理，处理出对于每一个前缀它的 hash 值对应的末尾节点位置，这个可以用 umap 存，令这个 umap 为 $mp$。

然后我们对于 $i+1$ 这个位置，我们可以二分求出最远的满足不失配的位置 $r$，然后显然 $f_i=r+1$。

这个二分显然具有单调性，因为你令 $j<r$，若 $S[i+1,r]$ 满足不失配，则由题它的前缀串 $S[i+1,j]$ 一定不失配，二分有正确性。

如何快速判断 $S[i+1,r]$ 是否失配，只需在我们预处理的 $mp$ 上查询这个哈希值位置是否有标记即可。

于是我们可以在 $O(n \log n)$ 的时间内快速求出 $f$ 数组。

这时候计算答案就是简单的，你考虑用 $f$ 快速模拟匹配，即从 $x=l-1$ 开始跳（$l-1$ 是根据 $f$ 数组的定义）。
- 若 $f_x\le r$，直接跳到下一个失配的位置，失配次数 $ans$ 增加 $1$，令 $x=f_x$，然后重复 $1$ 操作。
- 若 $f_x>r$，说明你找到了答案，直接输出 $ans$，以及当前最后匹配成功的串 $S[x+1,r]$ 在 trie 上的末尾节点位置 $mp_{S[x+1,r]}$ 即可。

然后注意到没有修改，这个跳的过程可以用倍增优化至 $O(n\log n)$。

于是我们做完了。

预处理 $mp$ 时间复杂度大常数 $O(n)$，二分求 $f$ 数组时间复杂度 $O(n \log n)$，查询时倍增跳时间复杂度 $O(n \log n)$，时间限制 $6s$，轻松跑过。

tips:
- 我的必须要用双 hash，我使用单 hash 被卡了赛时两发罚时，除非你写法特别优秀。~~其实是我写的太丑了呜呜呜。~~
- 多测记得清空。
### 代码实现
代码中使用了倍增优化，所以原 $f$ 数组被改成了 $f_{j,i}$ 表示从位置 $i+1$ 开始 $2^j$ 次失配最后到达的位置。

预处理显然是 $f_{j,i}=f_{j-1,f_{j-1,i}}$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int unsigned long long//这是坏习惯，不需要学。
//本来用的自然溢出被卡了，我只是太懒了，不想改，这样也能过
const int N=2e5+5;
const int jin=131;
const int mod0=1e9+7;
const int mod1=1e9+9;
int n,m,q,head[N],nxt[N],to[N],tot;
int pw0[N],pw1[N],ha0[N],ha1[N];
char ch[N];
unordered_map<int,int>mp;
int f[20][N];
void add(int u,int v,char c){
	to[++tot]=v;
	ch[tot]=c;
	nxt[tot]=head[u];
	head[u]=tot;
}
int pack(int a,int b){
	return a*(int)mod1+b;
}
void dfs(int x,int a0,int a1){
	mp[pack(a0,a1)]=x;//两个哈希合并算贡献
	for(int i=head[x];i;i=nxt[i]){
		dfs(to[i],(a0*jin+ch[i])%mod0,(a1*jin+ch[i])%mod1);
	}
}//dfs 整颗 trie 预处理 mp 数组
void init(){
	for(int i=0;i<=18;i++)f[i][m+1]=m+1;
	for(int i=1;i<=18;i++){
		for(int j=0;j<=m;j++){
			if(f[i-1][j]>m)f[i][j]=f[i-1][j];
			else f[i][j]=f[i-1][f[i-1][j]];
		}
	}
}//倍增预处理
int get(int l,int r){
	int len=r-l+1;
	int a=(ha0[r]-ha0[l-1]*pw0[len]%mod0+mod0)%mod0;
	int b=(ha1[r]-ha1[l-1]*pw1[len]%mod1+mod1)%mod1;
	return pack(a,b);
}
void w(){
	cin>>n>>m>>q;
	tot=0;
	for(int i=0;i<=n;i++)head[i]=0;
	for(int i=1;i<=n;i++){
		int x;
		string s;
		cin>>x>>s;
		add(x,i,s[0]);
	}
	string s;
	cin>>s;
	s="S"+s;
	pw0[0]=pw1[0]=1;
	ha0[0]=ha1[0]=0;
	for(int i=1;i<=m;i++){
		pw0[i]=pw0[i-1]*jin%mod0;
		pw1[i]=pw1[i-1]*jin%mod1;
		ha0[i]=(ha0[i-1]*jin+s[i])%mod0;
		ha1[i]=(ha1[i-1]*jin+s[i])%mod1;
	}//hash 预处理
	mp.clear();
	dfs(0,0,0);
	for(int i=0;i<=m;i++){
		int l=0,r=m-i+1;
		while(l+1<r){
			int mid=(l+r)>>1;
			if(mp.count(get(i+1,i+mid)))l=mid;
			else r=mid;
		}
		f[0][i]=i+r;
	}//二分求 f 数组
	init();
	while(q--){
		int l,r;
		cin>>l>>r;
		l--;
		int ans=0;
		for(long long i=18;i>=0;i--){
			if(f[i][l]<=r){
				ans+=1ull<<i;//倍增一次性统计 2^i 次失配贡献
				l=f[i][l];//倍增往后跳
			}
		}
		cout<<ans<<" "<<mp[get(l+1,r)]<<"\n";
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int T;
	cin>>T;
	while(T--){
		w();
	}
	return 0;
}

```
