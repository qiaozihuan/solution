题目大意：
```
xx 文语法规则

词性：n. 名词，v. 动词，a. 形容词
名词短语：n. + a. + a. + ...
动词短语：v. + a. + a. + ...
句子：名词短语 + 动词短语 + 名词短语 + 动词短语 + ...
```
先给定一个字典，包含词性和单词。数量 $N\le 1000$，长度 $\le 20$。

之后给定一段没有空格，句号的话（$|S|\le 5120$），要求加上空格，句号，使得构成的句子数量最少，在此基础上，使得总空格数量最少。只需要输出句子数量，和空格隔出来的单词数。
***

考虑用 DP 解决此问题。  
一个位置的 DP 值有两个参数，其一是文章数量，其二是单词数量，用个 pair 来刻画。  
设 $dp[i][.]$ 表示由 $S[1\cdots i]$ 一段，构成的答案。  
$dp[.][0]$ 表示，新一句话形式如 $\cdots N. V.$。  
$dp[.][1]$ 表示，新一句话形式如 $\cdots V. N.$。  
$dp[.][2]$ 表示，可以在 $.$ 后，新开一句话。

然后转移就可以了。最终答案就是 $dp[L][2]$。

转移的部分，可以简单推出。然后用 trie 加速判断词性，就行了。

code: 
```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 6000
#define F(i,x,y) for(int i=x;i<=y;++i)
#define ck(x,y) x=min(x,y)
#define ck1(x,y,z) x=min(x,z),y=min(y,z)
using pi=pair<int,int>;
int n,j,L;
char s[N],T[N];
pi f[N][3];
struct Trie {
  int cnt=1,rt=1;
  struct node {
    int son[26];
    bool tag[3];
  } p[N<<5];
#define Gi i=&p[u].son[*s-'a']
  void ins(char *s,int v) {
    int u=rt,*i;
    for(;*s;++s,u=*i) 
      !*(Gi)&&(*i=++cnt);  
    p[u].tag[v]=1;
  }
  bool *qry(char *s,int len) {
    int u=rt,*i;
    for(;len;++s,u=*i,--len)
      if(!*(Gi)) return p[0].tag;
    return p[u].tag;
  }
} trie;
pi A(pi x,bool as=0) {
  return {x.first+as,x.second+1};
}
main() {
  cin>>n;
  F(i,1,n) {
    cin>>s;
    for(j=0;*s^"nva"[j];) ++j;
    trie.ins(s+2,j);
  }
  cin>>T+1,L=strlen(T+1)-1;
  memset(f,0x3f,sizeof f),f[0][2]={0,0};
  F(i,1,L) F(j,max(i-20,0),i-1) {
    bool *B=trie.qry(T+j+1,i-j);
    pi newl=min(A(f[j][0]),A(f[j][2],1));
    if(B[0]) ck1(f[i][1],f[i][2],newl);
    if(B[1]) ck1(f[i][0],f[i][2],A(f[j][1]));
    if(B[2]) ck(f[i][0],newl),ck(f[i][1],A(f[j][1]));
  }
  auto[x,y]=f[L][2];
  cout<<x<<endl<<y;
}
```
