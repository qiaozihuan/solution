退役啦，最后做个 1k $AC$。

对字符串计数，我们想到利用 Trie 来压字符串状态，即节点代表唯一字符串，这样只需要数树上的合法节点数量就是答案，初始的合法节点只有原串。

1. 输入

称可到达的字符串状态为点亮的节点。

输入字符 `c` 操作就是所有点亮节点能够延伸出一个儿子 $c$，但是不一定每个点亮节点原来都没有这个 $c$ 儿子，这一部分**并不会**产生新的贡献。

由此我们知道贡献就是当前状态下没有儿子 $c$ 的点亮节点个数，设 $f_c$ 表示有儿子 $c$，且 $c$ 为点亮点的个数。

$$ans \leftarrow ans \times 2-f_c$$

同时更新 $f_c=ans$，注意是原来的 $ans$，因为原来的每个节点，不管有没有点亮的儿子 $c$，现在都有儿子 $c$ 了，反证可知不会算多。

2. 退格

如果我们先输入**新的**的字符，再退格，等价于没有输入这个字符，原来没输入的状态也是点亮节点，没有贡献产生。

由此我们可以知道贡献只会在**原有**的字符串退格产生，且每次只会增加一，可以想象 Trie 最初是一条链，**原链**下面挂了一堆点亮节点，每次从**原串代表节点**向上跳链，并更新**原串代表节点**。

$code$

```cpp
#include<bits/stdc++.h>
#define int long long
#define pt putchar(' ')
#define nl puts("")
#define pi pair<int,int>
#define pb push_back
#define go(it) for(auto &it:as[x])
using namespace std;

const int N=5e6+10,Q=19260817;
int n,m,ans=1;
int f[N];
char s[N],t[N];

int fr(){
    int x=0,flag=1;
    char ch=getchar();
    while(ch<'0' || ch>'9'){
        if(ch=='-') flag=-1;
        ch=getchar();
    }
    while(ch>='0' && ch<='9'){
        x=x*10+(ch-'0');
        ch=getchar();
    }
    return x*flag;
}
void fw(int x){
	if(x<0) putchar('-'),x=-x;
    if(x>9) fw(x/10);
    putchar(x%10+'0');
}
inline int max(int a,int b){return a>b?a:b;}
inline int min(int a,int b){return a<b?a:b;}

signed main()
{
	n=fr(),m=fr();
	scanf("%s%s",s+1,t+1);
	for(int i=1,nps=n;i<=m;i++)
	{
		int c=t[i]-'A';
		if(t[i]!='u')
		{
			int org=f[c];
			f[c]=ans,ans=(ans*2%Q-org+Q)%Q;
		}
		else if(nps)
			c=s[nps--]-'A',(f[c]+=1)%=Q,(ans+=1)%=Q;
	}
	fw(ans);
	return 0;
}
```
