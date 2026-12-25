$O(n^3)$ DP 是显然的，对于两个串 $s,t$，设 $f_{i,j}$ 表示 $s$ 的前 $i$ 位和 $t$ 的前 $j$ 位匹配最少需要的操作数，有 $f_{i,j}=\min(f_{i-1,j}+1,f_{i,j-1}+1,f_{i-1,j-1}+[s_i\ne t_j])$，这个 DP 可以继承，所以是 $O(n^3)$ 的。

发现上面那个做法单次 DP 是 $O(n^2)$ 的因为 $n$ 很大，发现 $k$ 很小，考虑设计状态时改成和 $k$ 相关的，从而使单次复杂度变为 $O(k^2)$。

设 $f_{i,j}$ 表示操作 $i$ 次，二者长度差为 $j$ 时最大的匹配长度（$j$ 可以 $<0$）。

对于每一种状态确定了下一次匹配的起点，$s$ 的起点是 $f_{i,j}+1$，$t$ 的起点是 $f_{i,j}+j+1$，此时可以跳过一些已经匹配好的，即二者此时的最长公共前缀，这个是后缀数组板子，二分哈希也能做，即：

$$f_{i,j}=f_{i,j}+lcp(s[f_{i,j}+1,|s|],t[f_{i,j}+j+1,|t|])$$

接下来考虑转移：

$$
\begin{cases}
f_{i+1,j-1}=\max(f_{i+1,j-1},f_{i,j}+1)\\
f_{i+1,j}=\max(f_{i+1,j},f_{i,j}+1)\\
f_{i+1,j+1}=\max(f_{i+1,j+1},f_{i,j})\\
\end{cases}$$

分别对应添加、修改和删除操作。

由此枚举起点跑 DP 即可，发现 $i\in[0,k],j\in[-k,k]$，所以单次 DP 复杂度为 $O(k^2)$，总复杂度为 $O(nk^2)$（用二分哈希多个 $\log$），对于每个 $j$ 若存在 $f_{i,j}=|s|$ 则 $ans+1$，轻松最优解。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define endl '\n'
#define sort stable_sort
using namespace std;
const int N=1e5+10;
template<typename Tp> inline void read(Tp&x)
{
	x=0;register bool z=true;
	register char c=getchar_unlocked();
	for(;!isdigit(c);c=getchar_unlocked()) if(c=='-') z=0;
	for(;isdigit(c);c=getchar_unlocked()) x=(x<<1)+(x<<3)+(c^48);
	x=(z?x:~x+1);
}
template<typename T,typename ...Tp> inline void read(T &x,Tp &...y){read(x);read(y...);}
template<typename Tp> inline void wt(Tp x){if(x>9)wt(x/10);putchar_unlocked((x%10)+'0');}
template<typename Tp> inline void write(Tp x){if(x<0)putchar_unlocked('-'),x=~x+1;wt(x);}
template<typename T,typename ...Tp> inline void write(T x,Tp ...y){write(x);putchar_unlocked(' ');write(y...);}
int k,n,m,ans,f[7][12]; char s[N],t[N];
class suffix_array 
{
	private:
		int n,sa[N],rk[N],id[N],cnt[N],key[N],oldrk[N],height[N],mn[20][N];
		inline void count_sort(int n,int m)
		{
			memset(cnt,0,4*(m+1));
			for(int i=1;i<=n;i++) cnt[key[i]=rk[id[i]]]++;
			for(int i=1;i<=m;i++) cnt[i]+=cnt[i-1];
			for(int i=n;i;i--) sa[cnt[key[i]]--]=id[i];
		}
	public:
		inline void init(int len)
		{
			n=len; int m=27,w,tot=0,num=0;
			for(int i=1;i<=n;i++) rk[id[i]=i]=s[i]-'A'+1,key[i]=rk[id[i]];
			for(count_sort(n,m),w=1;w<n&&tot!=n;w<<=1,m=tot,num=0)
			{
				for(int i=n;i>=n-w+1;i--) id[++num]=i;
				for(int i=1;i<=n;i++) (sa[i]>w)&&(id[++num]=sa[i]-w);
				count_sort(n,m),memcpy(oldrk,rk,4*(n+1)),tot=0;
				for(int i=1;i<=n;i++)
					rk[sa[i]]=(tot+=(oldrk[sa[i]]!=oldrk[sa[i-1]]||oldrk[sa[i]+w]!=oldrk[sa[i-1]+w]));
			}
			for(int i=1,k=0;i<=n;i++) if(rk[i])
			{for(k-=!!k;s[i+k]==s[sa[rk[i]-1]+k];k++); height[rk[i]]=k;}
			memset(mn,0x3f,sizeof(mn));
			for(int i=1;i<=n;i++) mn[0][i]=height[i];
			for(int i=1;i<=__lg(n);i++) for(int j=1;j<=n;j++)
				mn[i][j]=min(mn[i-1][j],mn[i-1][j+(1<<(i-1))]);
		}
		inline int lcp(int l,int r,int t=0)
		{
			((l=rk[l])>(r=rk[r]))&&(l^=r^=l^=r),t=__lg(r-(++l)+1);
			return (!l||!r)?0:min(mn[t][l],mn[t][r-(1<<t)+1]);
		}
}sa;
inline int lcp(int x,int y) {return min({sa.lcp(x,n+y+1),n-x+1,m-y+1});}
inline void solve(int st)
{
	memset(f,-1,sizeof(f)),f[0][k]=0;
	for(int i=0;i<=k;i++) for(int j=0,h;j<=(k<<1);j++) 
		if(f[i][j]!=-1&&f[i][j]+(h=j-k)>=0&&st+f[i][j]+h-1<=m)
		{
			f[i][j]+=lcp(f[i][j]+1,st+f[i][j]+h);
			if(i==k) continue;
			(j)&&(f[i+1][j-1]=max(f[i+1][j-1],f[i][j]+(f[i][j]!=n)));
			f[i+1][j]=max(f[i+1][j],f[i][j]+(f[i][j]!=n));
			f[i+1][j+1]=max(f[i+1][j+1],f[i][j]);
		}
	for(int i=0;i<=(k<<1);i++) for(int j=0;j<=k;j++)
		if(f[j][i]==n&&i-k+n>0&&st+i-k+n-1<=m) {ans++; break;}
}
signed main()
{
	read(k),scanf("%s%s",s+1,t+1),n=strlen(s+1),m=strlen(t+1);
	s[n+1]='[',strcat(s+1,t+1),sa.init(n+m+1);
	for(int i=1;i<=m;i++) solve(i); write(ans);
}
```
