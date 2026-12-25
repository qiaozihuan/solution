# NOI2000 古城之谜

## 首先，要看懂题

给你一个词典（有 $n\le 1000$ 个单词），并且给你每个单词的词性。**一个同样的单词可能有不同的词性**，处理时候我们视为不同的单词。

给你一篇文章，长度 $\le 5000$，要求把这篇文章划分为**最少的句子**，在最少的句子之上，再划分为**最少的单词**。

讲一下这道题中的**语法**。

**单词**要求出现在字典里过，有 **名词，动词，辅词** 三种不同的类型。

（**辅词**相当于英语语境之中的 副词 或者 形容词）。

**动词短语** 为 **若干个辅词** + **动词**。

**名词短语** 为 **若干个辅词** + **名词**。

**句子** 为 名词短语 + 动词短语 + 名词短语 + 动词短语 …… 的结构，要求至少有一个名词短语，**两种词性的短语必须交替出现**。

---

## 考虑用 DP 处理

设 $f[i][j][p]$ 为：有 $i$ 个句子，到了第 $j$ 位，词性为 $p$，有最少多少个单词。

为了方便分清楚动词短语、名词短语，我们把**辅词**分为**副词**和**形容词**。

那么讨论一下，能转移到什么状态：

+ **名词**：($p=0$)
  + 接下一个**副词**；
  + 接下一个**动词**；
  + 结束句子，接下一个**形容词**；
  + 结束句子，接下一个**名词**；
+ **动词**：($p=1$)
  + 接下一个**形容词**；
  + 接下一个**名词**；
+ **形容词**：($p=2$)
  + 接下一个**形容词**；
  + 接下一个**名词**；
+ **副词**：($p=3$)
  + 接下一个**副词**；
  + 接下一个**动词**。

我们可以先滚动一波空间，然后暴力枚举 $k$（因为单词长度不超过 $20$，所以 $j<k\le j+20$），所以 暴力+Trie 即可通过此题。（虽然是 $20\times ans\times 5000\times 16$ 的运算量，但是开了开 O2，稍加剪枝之后完全可以过）。

```cpp
#include<bits/stdc++.h>
#define fo(i,a,b) for(I i(a),_ed(b);i<=_ed;++i)
using namespace std;using I=int;using LL=long long;using V=void;
const I NL=25005;
struct trie{
	I tr[NL][26],cnt=1;bool end[NL];
	V ins(string s){I p=1;
		for(I i:s)if(I&q=tr[p][i-'a'])p=q;
		else p=q=++cnt;
		end[p]=1;
	}
}v,n,a;
I m,lens;string s;
const I N=5005;
I f[2][N][4];
const I turn[4][4]={
{2,1,2,1},
{1,0,1,0},
{1,0,1,0},
{0,1,0,1}};
const I inf=0x3f3f3f3f;
V ckm(I&x,I y){
	if(x>y)x=y;}
I main(){ios::sync_with_stdio(0);cin.tie(0);
	cin>>m;
	fo(i,1,m){char cx,c;string nam;
		cin>>cx>>c>>nam;
		if(cx=='a')a.ins(nam);
		if(cx=='v')v.ins(nam);
		if(cx=='n')n.ins(nam);
	}cin>>s;
	lens=s.size()-1;s='#'+s;
	memset(f,0x3f,sizeof(f));
	f[0][0][2]=0;
	fo(t,0,lens){
		I cur=t&1,pv,pn,pa;bool chkv,chkn,chka;
		fo(i,0,lens-1){
			pv=pn=pa=1;
			fo(j,i+1,min(i+20,lens)){
				I c=s[j]-'a';
				pv=v.tr[pv][c];chkv=v.end[pv];
				pn=n.tr[pn][c];chkn=n.end[pn];
				pa=a.tr[pa][c];chka=a.end[pa];
				if(!pv&&!pn&&!pa)break;
				fo(lasid,0,3)if(f[cur][i][lasid]!=inf)
				fo(curid,0,3){
					I num=turn[lasid][curid];
					if(!num||(curid==0&&!chkn)||
					(curid==1&&!chkv)||
					(curid>=2&&!chka))continue;
					I nexp=cur^(num>1||t==0);
					ckm(f[nexp][j][curid],f[cur][i][lasid]+1);
				}
			}
		}
		I ans=min(f[cur][lens][0],f[cur][lens][1]);
		if(ans<inf){
			printf("%d\n",t);
			printf("%d\n",ans);
			break;
		}
		memset(f[cur],0x3f,sizeof(f[cur]));
	}
	return 0;}
```
