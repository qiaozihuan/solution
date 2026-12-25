好难懂的题面。

其实就一句话，如果 $s[i-a-b+2,i-a+1]=s[i-b+1,i]$ 就可以进行复制，发现这就是从前一个相同的子串跳过来，不难想到设计一个 $f_i$ 表示前 $i$ 个字符的最小花费，显然有 $f_i=\min\{f_{i-1}+1,f_{i-b}+3\}$，即如果 $s[i-b+1,i]$ 这个子串在前面出现过，那么就可以从 $i-b$ 转移过来。可以知道我们会从以 $i$ 结尾的最长的一个后缀转移过来，而且这个后缀在 $i$ 前面已经出现过一次，因为 $f$ 是递增的吧。

显然 SAM 可以处理。对原串建出 SAM，然后找最长的满足条件的后缀可以在 Parent tree 上倍增找出来。具体来说每个节点记录结束位置，然后沿 link 更新每个等价类的最早结束位置。

然后就可以 $O(n\log n)$ 了，注意把 `\r` 删掉。

::::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5,INF=1e9;
int lst,pos,f[N],d[N],id[N],p[N][21];
struct node{int len,ans,link,ch[53];}t[N];
inline int New(){return pos=pos+1,t[pos].link=-1,pos;}
inline int F(char ch)
{
	if(ch>='a' and ch<='z')return ch-'a';
	else if(ch>='A' and ch<='Z')return ch-'A'+26;
	else return 52;
}
int insert(char c)
{
	int p=lst,cur=New();
	lst=cur,t[cur].len=t[p].len+1,t[cur].ans=t[cur].len;
	while(p!=-1 and !t[p].ch[F(c)])t[p].ch[F(c)]=cur,p=t[p].link;
	if(p==-1)return t[cur].link=0,cur;
	int q=t[p].ch[F(c)];
	if(t[p].len+1==t[q].len)return t[cur].link=q,cur;
	int clone=New();
	t[clone]=t[q],t[clone].len=t[p].len+1,t[clone].ans=INF,t[q].link=t[cur].link=clone;
	while(p!=-1 and t[p].ch[F(c)]==q)t[p].ch[F(c)]=clone,p=t[p].link;
	return cur;
}
int find(int x,int k)
{
	int now=x;
	for(int i=__lg(pos);i>=0;i--)if(p[now][i] and t[p[now][i]].ans>=k)now=p[now][i];
	if(p[now][0] and t[p[now][0]].ans<k)return p[now][0];
	else return -1;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int n;
	string s;
	getline(cin,s);
	if(!s.empty() and s.back()=='\r')s.pop_back();
	n=s.size(),s=" "+s,t[0].link=-1;
	for(int i=1;i<=n;i++)d[i]=insert(s[i]);
	iota(id+1,id+1+pos,1),sort(id+1,id+1+pos,[&](int &a,int &b){return t[a].len>t[b].len;});
	for(int i=1;i<=pos;i++)t[t[id[i]].link].ans=min(t[t[id[i]].link].ans,t[id[i]].ans),p[i][0]=t[i].link;
	for(int j=1;j<=__lg(pos);j++)for(int i=1;i<=pos;i++)p[i][j]=p[p[i][j-1]][j-1];
	for(int i=1;i<=n;i++)
	{
		f[i]=f[i-1]+1;
		int x=find(d[i],i);
		if(x!=-1)f[i]=min(f[i],f[i-t[x].len]+3);
	}
	cout<<f[n]<<"\n";
	return 0;
}
```
::::
