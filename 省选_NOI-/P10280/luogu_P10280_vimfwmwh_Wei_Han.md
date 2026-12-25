假设交换两位置的距离为 $m$，那么交换次数为 $\left \lceil \frac{m}{k} \right \rceil$，考虑到这点，显然，取上整有时会带来多余的一次，那么我们就要尽量让这一次多余的跳的最近。

那么贪心思路就让 $\left \lceil \frac{m}{k} \right \rceil$ 最小，且找到一个位置 $j$ 使得 $\left \lceil \frac{i-j}{k} \right \rceil \times k - (i-j)$ 最小,推一下可以发现，最优的时候为 $i\equiv j~(mod~k)$，注意到这个问题可以二分处理，但是带删除，用```set```维护即可。

注意实现时按照取模后的值插入```set```，假如当前```set```不为空，二分找到最优位置即可。

时间复杂度 $O(n\log n)$。
### Code
```cpp
#include<bits/stdc++.h>
#define INF 0x3f3f3f3f3f3f3f3f
#define pr printf("\n")
#define pp printf(" ")
#define pii pair<ll,ll>
#define mem(aa,bb) memset(aa,bb,sizeof(aa))
#define fo(a,i,b) for(ll i = a ; i <= b ; i ++ )
#define Fo(a,i,b) for(ll i = a ; i >= b ;-- i  )
#define min(a,b) (a>b?b:a)
#define bug(x,y) (x<1||y<1||x>15||y>15)
using namespace std;
typedef long long ll;
typedef double db;
const int N=2e6+5;
inline void read(ll &opp){ll x=0,t=1;char ch;ch=getchar();while(ch<'0'||ch>'9'){if(ch=='-'){t=-1;}ch=getchar();}while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}opp=x*t;return; }
inline void wr(ll x){if(x<0){putchar('-');x=-x;}if(x>9){wr(x/10);}putchar(x%10+'0');}
ll n,k;
string s1,s2;
set<pii> s[2];// 01 10 
signed main(){
	read(n),read(k);
	cin>>s1>>s2;
	s1=" "+s1;s2=" "+s2;
	ll sum=0;
	fo(1,i,n){
		if(s1[i]!=s2[i]){
			ll op1=s1[i]-'0';
			if(s[op1].empty()) s[!op1].insert({i%k,i});
			else{
				auto it=s[op1].lower_bound({i%k,0});
				if(it==s[op1].end()) it=s[op1].begin();
				sum+=(i-((*it).second)-1)/k+1,s[op1].erase(it);
			}
		}
	}
	wr(sum);
	return 0;
}
``````
