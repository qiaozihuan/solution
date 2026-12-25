经过思考，放弃从字符串角度考虑

从每个数字的取值角度考虑，如果说规定某些数应该相等，那么这些数字对于答案的贡献就是$10$（乘法原理），接下来我们考虑怎么维护哪些数应该相等，由于相等关系具有传递性，我们可以使用并查集来维护

定义最终连通块个数为$i$，答案就是$9\times 10^{i-1}$

可是暴力合并时间复杂度为$O(nm)$，不能过，怎么办？

利用倍增的思想，将$[x,x+2^i-1]$这一段单独提出作为一个新点，这样合并的时候只需要二进制拆分区间长度即可

如何统计答案？考虑现在的一个连通关系$[x,fa(x)]$，我们同时将$x$与$fa(x)$拆成两半，然后两者左区间相连，右区间相连，实际上并不用拆分，因为一个区间的$\frac{1}{2}$已经是一个单独提出的点了

下面的代码记录了一个区间（点）的左儿子和右儿子，类似线段树
```
#include<bits/stdc++.h>
#define int LL
#define LL long long
using namespace std;
int inline read(){
    int num=0,neg=1;char c=getchar();
    while(!isdigit(c)){if(c=='-')neg=-1;c=getchar();}
    while(isdigit(c)){num=(num<<3)+(num<<1)+c-'0';c=getchar();}
    return num*neg;
}
const int maxn=100010,mod=1e9+7;
int n,m,fa[maxn*30],ans,id[maxn][20],tot,ls[maxn*30],rs[maxn*30];
int Pow(int x,int y){int ans=1;while(y){if(y&1)ans=ans*x%mod;x=x*x%mod;y>>=1;}return ans;}
int Find(int x){return fa[x]==x?x:fa[x]=Find(fa[x]);}
void Merge(int x,int y){x=Find(x);y=Find(y);fa[x]=y;}
signed main()
{
	n=read();m=read();
	for(int i=19;i>=0;i--)for(int x=1;x+(1<<i)-1<=n;x++)id[x][i]=++tot;
	for(int i=19;i>=1;i--)
		for(int x=1;x+(1<<i)-1<=n;x++){
			ls[id[x][i]]=id[x][i-1];
			rs[id[x][i]]=id[x+(1<<i-1)][i-1];
		}
	for(int i=1;i<=tot;i++)fa[i]=i;
	for(int i=1;i<=m;i++){
		int l1=read(),r1=read(),l2=read(),r2=read();int len=r1-l1+1;
		for(int j=19;j>=0;j--)if(len>=(1<<j)){Merge(id[l1][j],id[l2][j]);l1=l1+(1<<j);l2=l2+(1<<j);len-=(1<<j);}
	}
	for(int i=19;i>=1;i--)
		for(int j=1;j+(1<<i)-1<=n;j++){
			int x=Find(id[j][i]);Merge(ls[id[j][i]],ls[x]);Merge(rs[id[j][i]],rs[x]);
		}
	for(int i=1;i<=n;i++)if(id[i][0]==Find(id[i][0]))ans++;
	printf("%lld",9*Pow(10,ans-1)%mod);return 0;
}
```
