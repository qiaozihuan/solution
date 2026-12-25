这题有紫？

## Solution

不难发现，题目本质是求下图同余方程组是否有解，不妨设 $c_{i,j}$ 为发现该密室时指针所指向的格子的编号：

$$
\left\{\begin{matrix} 
 x\equiv c_{i,1} \mod b_{i,1}\\ 
 x\equiv c_{i,2} \mod b_{i,2} \\
 \cdots \\
 x\equiv c_{i,a_i} \mod b_{i,a_i}
\end{matrix}\right.
$$

如果该同余方程组只有两项，就有一个很显然的做法。

$$
\left\{\begin{matrix} 
 x = b_{i,1}k_1 + c_{i,1} \\ 
 x = b_{i,2}k_2 + c_{i,2}
\end{matrix}\right. 
\\
\Leftrightarrow 
b_{i,1}k_1 + c_{i,1} = b_{i,2}k_2 + c_{i,2}
\\
\Leftrightarrow 
b_{i,1}k_1 + b_{i,2}k_2 = c_{i,2} - c_{i,1}
$$

根据裴蜀定理，$b_{i,1}k_1 + b_{i,2}k_2$ 的最小正整数解为 $\gcd(b_{i,1}, b_{i,2})$，此时该不定方程有解当且仅当 $\gcd(b_{i,1}, b_{i,2}) \mid \lvert c_{i,1} - c_{i,2}\rvert$，同时这也是该同余方程组有解的条件。

考虑扩展到 $n$ 维情况，神说只要任意两个方程组成的 $2$ 维方程组有解，原方程组就有解。

所以 $O(n^2 \log_2 n)$ 拿下。

## Code

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace fast_IO{
    #define IOSIZE (1<<20)
    char ibuf[IOSIZE],obuf[IOSIZE];char*p1=ibuf,*p2=ibuf,*p3=obuf;
    #ifdef ONLINE_JUDGE
    #define putchar(x)((p3==obuf+IOSIZE)&&(fwrite(obuf,p3-obuf,1,stdout),p3=obuf),*p3++=x)
    #endif
    #define isdigit(ch)(ch>47&&ch<58)
    #define isspace(ch)(ch<33)
    template	<typename T>inline T    read(){T s=0;int w=1;char ch;while(ch=getchar(),!isdigit(ch)and(ch!=EOF))if(ch=='-')w=-1;if(ch==EOF)return false;while(isdigit(ch))s=s*1+ch-48,ch=getchar();return s*w;}template<typename T>inline bool read(T&s){s=0;int w=1;char ch;while(ch=getchar(),!isdigit(ch)and(ch!=EOF))if(ch=='-')w=-1;if(ch==EOF)return false;while(isdigit(ch))s=s*10+ch-48,ch=getchar();return s*=w,true;}template<typename T>inline void print(T x){if(x<0)putchar('-'),x=-x;if(x>9)print(x/10);putchar(x%10+48);}inline bool read(char&s){while(s=getchar(),isspace(s));return true;}inline bool read(char*s){char ch;while(ch=getchar(),isspace(ch));if(ch==EOF)return false;while(!isspace(ch))*s++=ch,ch=getchar();*s='\000';return true;}inline void print(char x){putchar(x);}inline void print(char*x){while(*x)putchar(*x++);}inline void print(const char*x){for(int i=0;x[i];i++)putchar(x[i]);}inline bool read(std::string&s){s="";char ch;while(ch=getchar(),isspace(ch));if(ch==EOF)return false;while(!isspace(ch))s+=ch,ch=getchar();return true;}inline void print(std::string x){for(int i=0,n=x.size();i<n;i++)putchar(x[i]);}inline bool read(bool&b){char ch;while(ch=getchar(),isspace(ch));b=ch^48;return true;}inline void print(bool b){putchar(b+48);}template<typename T,typename...T1>inline int read(T&a,T1&...other){return read(a)+read(other...);}template<typename T,typename...T1>inline void print(T a,T1...other){print(a),print(other...);}struct Fast_IO{~Fast_IO(){fwrite(obuf,p3-obuf,1,stdout);}}jyt;template<typename T>Fast_IO&operator>>(Fast_IO&jyt,T&b){return read(b),jyt;}template<typename T>Fast_IO&operator<<(Fast_IO&jyt,T b){return print(b),jyt;}
    struct IO{static const int S=1<<21;char buf[S],*p1,*p2;int st[105],Top;~IO(){clear();}inline void clear(){fwrite(buf,1,Top,stdout);Top=0;}inline void pc(const char c){Top==S&&(clear(),0);buf[Top++]=c;}inline char gc(){return p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++;}IO&operator>>(char&x){while(x=gc(),x==' '||x=='\n');return*this;}template<typename T>IO&operator>>(T&x){x=0;bool f=0;char ch=gc();while(ch<'0'||ch>'9'){if(ch=='-')f^=1;ch=gc();}while(ch>='0'&&ch<='9')x=(x<<3)+(x<<1)+ch-'0',ch=gc();f?x=-x:0;return*this;}IO&operator<<(const char c){pc(c);return*this;}template<typename T>IO&operator<<(T x){if(x<0)pc('-'),x=-x;do{st[++st[0]]=x%10,x/=10;}while(x);while(st[0]){pc('0'+st[st[0]--]);}return*this;}}ld;
} using namespace fast_IO;
#define ll long long
#define ull unsigned long long
#define REP(i, l, r) for (int i = l; i <= r; ++i)
#define PER(i, l, r) for (int i = l; i >= r; --i)
#define rep(i, l, r) for (int i = l; i < r ; ++i)
#define per(i, l, r) for (int i = l; i > r ; --i)
// #define ld cin
// #define jyt cout
// #define int long long
const int N = 114 + 7;
const int inf = 1e9 + 7;
const ll linf = 1e18 + 7;
const int P = 998244353;
namespace MG42 {
    int T, n, a[N], crc[N];
    signed main() {
        ld >> T;
        while (T--) {
            ld >> n;
            int flag = 1;
            REP(i, 1, n) {
                ld >> a[i] >> crc[i];
                REP(j, 1, i - 1) flag &= (abs(crc[i] - crc[j]) % __gcd(a[i], a[j]) == 0);
            }
            jyt << (flag ? "possible\n" : "impossible\n");
        }
        return 0; 
    }
}
signed main() {
//	freopen("std.in", "r", stdin);
//	freopen("user.out", "w", stdout);
//	ios::sync_with_stdio(false);
//	cin.tie(0), cout.tie(0);
    MG42::main();
    return 0;
}
```
