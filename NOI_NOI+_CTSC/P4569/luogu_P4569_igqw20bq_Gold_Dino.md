首先有一个贪心策略，如果一个串有一个后缀为禁忌，就一定会划分

考虑建出自动机后，在自动机上动态规划

$f_{u,i}$ 表示自动机上 $u$ 节点出发，再走 $i$ 步的期望

令 $v$ 为 $u$ 在自动机上走一个字符跳到的点

设 $\mathrm{flag}_u$ 为 $u$ 是否为禁忌

$$
f_{u,i}=\sum_v\frac{1}{\alpha}\begin{cases}f_{1,i-1}+1&\mathrm{flag}_v=1\\f_{v,i-1}&\mathrm{flag}_v=0\end{cases}
$$

由于总字符数是 $75$ 的，故矩阵快速幂

将式子改为枚举点，并累计系数，由于多加了 $1$，需要多加一项


```cpp
#include<bits/stdc++.h>
using namespace std;
#define ris(i,a,b) for(int i=a;i<=b;++i)
const int N=111;
int n,l,a;string s;
int tot=1,trie[N][26],fail[N],flag[N];
int que[N],head,tail;
double f[N],mat[N][N],tmp[N][N];
int main(){
	int p;
	ios::sync_with_stdio(0),cin.tie(0);
	cin>>n>>l>>a;
	ris(i,1,n){
		cin>>s;
		p=1;
		for(char c:s){
			int &v=trie[p][c-'a'];
			if(!v) v=++tot;
			p=v;
		}
		flag[p]=1;
	}
	fail[1]=1;
	que[(tail=head=1)++]=1;
	while(head<tail){
		int u=que[head++];
		flag[u]|=flag[fail[u]];
		ris(i,0,a-1)
			if(int v=trie[u][i]){
				que[tail++]=v;
				p=fail[u];
				while(p!=1&&!trie[p][i]) p=fail[p];
				if(trie[p][i]&&trie[p][i]!=v) fail[v]=trie[p][i];
				else fail[v]=1;
			}
	}
	ris(u,1,tot)
		if(flag[u])
			f[u]=1;
	f[tot+1]=1;
	mat[tot+1][tot+1]=1;
	ris(u,1,tot)
		ris(i,0,a-1){
			int v;
			p=u;
			while(p!=1&&!trie[p][i]) p=fail[p];
			if(trie[p][i]) v=trie[p][i];
			else v=1;
			if(flag[v]) mat[1][u]+=1.0/a,mat[tot+1][u]+=1.0/a;
			else mat[v][u]+=1.0/a;
		}
	while(l){
		if(l&1){
			memcpy(tmp[1],f,sizeof tmp[1]);
			memset(f,0,sizeof f);
			ris(i,1,tot+1)
				ris(j,1,tot+1)
					f[i]+=tmp[1][j]*mat[j][i];
		}
		memcpy(tmp,mat,sizeof tmp);
		memset(mat,0,sizeof mat);
		ris(i,1,tot+1)
			ris(j,1,tot+1)
				ris(k,1,tot+1)
					mat[i][j]+=tmp[i][k]*tmp[k][j];
		l>>=1;
	}
	printf("%lf",f[1]);
	return 0;
}
```
