妙啊。

考虑对平面按照 $\frac R2$ 分块。注意到有这样的性质：

1. 块内点互相可达。
2. 连边不会超过以他为中心的 $5\times 5$ 个块。

1 性质保证了若一个块内存在多于 3 个点则可以直接认为他们有奇环。

2 性质保证了可以暴力找到连边的所有点。只要边数不多复杂度就是对的。

用并查集判断是否存在奇环，考虑设块内存在 3 个点及以上的块为大块，少于的为小块。小块直接暴力与周围的点连边即可，大块每个点加一条 $(u,u)$ 的边就好了。

[AC 记录。](https://www.luogu.com.cn/record/264215166)

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
#define int long long
#define endl '\n'
using namespace std;
const int mod=998244353,inf=0x3f3f3f3f3f3f3f3f;
const int N=1e5+10,M=2e5+10;
mt19937 rnd(time(0));
namespace IO{
    char buff[1<<21],*p1=buff,*p2=buff;
    char getch(){
        return p1==p2&&(p2=((p1=buff)+fread(buff,1,1<<21,stdin)),p1==p2)?EOF:*p1++;
    }
    template<typename T>
    void read(T &x){
        char ch=getch();int fl=1;x=0;
        while(ch>'9'||ch<'0'){if(ch=='-')fl=-1;ch=getch();}
        while(ch<='9'&&ch>='0'){x=x*10+ch-48;ch=getch();}
        x*=fl;
    }
    template<typename T,typename ...Args>
    void read(T &x,Args& ...args){
        read(x);read(args...);
    }
    char obuf[1<<21],*p3=obuf;
    void putch(char ch){
        if(p3-obuf<(1<<21))*p3++=ch;
        else fwrite(obuf,p3-obuf,1,stdout),p3=obuf,*p3++=ch;
    }
    void pc(const char *s){
    	while(*s)putch(*s),s++;
    }
    char ch[100];
    template<typename T>
    void write(T x){
        if(!x)return putch('0');
        if(x<0)putch('-'),x*=-1;
        int top=0;
        while(x)ch[++top]=x%10+48,x/=10;
        while(top)putch(ch[top]),top--;
    }
    template<typename T,typename ...Args>
    void write(T x,Args ...args){
        write(x),putch(' '),write(args...);
    }
    void flush(){fwrite(obuf,p3-obuf,1,stdout);}
}
using namespace IO;
int n,R;
int X[N],Y[N];
map<pair<int,int>,vector<int>>mp;
int fa[N*2];
int find(int x){return fa[x]==x?x:fa[x]=find(fa[x]);}
void merge(int u,int v){fa[find(u)]=find(v);}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
//	freopen("eightfour.in","r",stdin);
//	freopen("eightfour.out","w",stdout);
	read(n,R);
	int B=(R+1)/2;
	for ( int i = 1 ; i <= n*2 ; i++ )fa[i]=i;
	for ( int i = 1 ; i <= n ; i++ )read(X[i],Y[i]);
	for ( int i = 1 ; i <= n ; i++ )mp[{X[i]/B,Y[i]/B}].push_back(i);
	for ( auto [pii,vec]:mp )
	{
//		cerr << pii.first << " " << pii.second << endl;
//		for ( auto x:vec )cerr << x << " ";
//		cerr << endl << endl;
		if(vec.size()>=3)for ( auto x:vec )merge(x,x+n);
		else{
			for ( int i = pii.first-2 ; i <= pii.first+2 ; i++ )
				for ( int j = pii.second-2 ; j <= pii.second+2 ; j++ )
				{
//					cerr << ":"<< i << " " << j << endl;
					if(mp.count({i,j}))
						for ( auto p:vec )
							for ( auto q:mp[{i,j}] )
								if(p!=q&&(X[p]-X[q])*(X[p]-X[q])+(Y[p]-Y[q])*(Y[p]-Y[q])<=R*R)
									merge(p,q+n),merge(p+n,q);
				}
		}
	}
	for ( int i = 1 ; i <= n ; i++ )write(find(i)==find(i+n));
	putch('\n');
	return flush(),0;
}
```
