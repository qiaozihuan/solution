猫饵锣粒原来是不和谐内容吗，为什么给删掉了。

观察到生成字符串等同于从 $x$ 出发到根的一段长为 $L$ 的前缀，因此考虑反向，从根开始到 $x$ 变成长为 $L$ 的后缀，且树上所有路径都可以看作这个形式。做一次 dfs 将整棵树合并成 Trie，然后离线建 GSAM。

然后问题就转变成统计从根开始到某一节点的长为 $L$ 的后缀有多少个和 $x$ 形成的字符串相同。那么我们需要找到 $x$ 形成的这个字符串的在哪个等价类里，答案就是这个等价类的 endpos 集合大小，集合大小在 link 上自底向上做一个合并就好啦。

我们可以找到 $x$ 在 SAM 里的对应节点，然后在 Parent tree 上倍增找到最高的 $len_u\ge L$ 的等价类，然后 $u$ 对应的等价类集合大小就是答案了。

这样大概是 $O((n+q)\log n)$ 的吧，应该吧。

对啊，那个直接在原树上 dfs 建 GSAM 的复杂度是不是有一些问题啊，为什么还是跑得这么快。

代码是楼下小卖部买的，可能有些问题，如果能找出问题就更好啦。

::::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=6e5+5;string s;
struct edge{int u,v,nxt;}e[2*N];
struct trie{int c,fa,cnt,ch[26];}tr[N];
struct node{int len,cnt,link,ch[26];}t[N];
int now,pos,idx=1,h[N],p[N],id[N],trpos[N],f[N][21];
inline int New(){return pos=pos+1,t[pos].link=-1,pos;}
inline void add(int u,int v){e[++now]={u,v,h[u]},h[u]=now;}
int insert(int u,char c)
{
	int v=c-'A';
	if(!tr[u].ch[v])tr[u].ch[v]=++idx,tr[idx].c=v,tr[idx].fa=u;
	return tr[u].ch[v];
}
int insert(int c,int lst)
{
	int p=lst,cur=New();
	t[cur].len=t[p].len+1;
	while(p!=-1&&!t[p].ch[c])t[p].ch[c]=cur,p=t[p].link;
	if(p==-1)return t[cur].link=0,cur;
	int q=t[p].ch[c];
	if(t[p].len+1==t[q].len)return t[cur].link=q,cur;
	int clone=New();
	t[clone]=t[q],t[clone].len=t[p].len+1,t[clone].cnt=0,t[q].link=t[cur].link=clone;
	while(p!=-1&&t[p].ch[c]==q)t[p].ch[c]=clone,p=t[p].link;
	return cur;
}
void dfs(int u,int fa)
{
	trpos[u]=insert(trpos[fa],s[u-1]),tr[trpos[u]].cnt=tr[trpos[u]].cnt+1;//Tree on Trie
	for(int i=h[u];i!=-1;i=e[i].nxt)if(e[i].v!=fa)dfs(e[i].v,u);
}
void init()
{
	queue<int>s;
	for(int i=0;i<26;i++)if(tr[1].ch[i])s.push(tr[1].ch[i]);
	while(!s.empty())
	{
		int u=s.front();
		s.pop();
		p[u]=insert(tr[u].c,p[tr[u].fa]),t[p[u]].cnt=tr[u].cnt;//Trie on SAM
		for(int i=0;i<26;i++)if(tr[u].ch[i])s.push(tr[u].ch[i]); 
	}
}
int find(int u,int k)
{
	int nxt=u;
	for(int i=__lg(pos);i>=0;i--)if(f[nxt][i] and t[f[nxt][i]].len>=k)nxt=f[nxt][i];
	return nxt;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int n,q;
	cin>>n>>q>>s;
	memset(h,-1,sizeof(h)),t[0].link=-1;
	for(int i=2;i<=n;i++)
	{
		int p;
		cin>>p;
		add(i,p),add(p,i);
	}
	trpos[0]=1,dfs(1,0),init(),iota(id+1,id+1+pos,1),sort(id+1,id+1+pos,[&](int &a,int &b){return t[a].len>t[b].len;});
	for(int i=1;i<=pos;i++)t[t[id[i]].link].cnt+=t[id[i]].cnt,f[id[i]][0]=t[id[i]].link;
	for(int j=1;j<=__lg(pos);j++)for(int i=1;i<=pos;i++)f[i][j]=f[f[i][j-1]][j-1];
	while(q--)
	{
		int x,l;
		cin>>x>>l;
		int ans=find(p[trpos[x]],l);
		cout<<t[ans].cnt<<"\n";
	}
	return 0;
}
```

::::
