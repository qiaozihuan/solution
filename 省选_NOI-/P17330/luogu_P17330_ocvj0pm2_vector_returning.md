重现赛场切了，但是我想抱怨一下，为什么仅包含单个二分的 $O(n\log n)$ 做法都不给过。  

### 分析性质  
注意到条件 $j-i+1\gt k$，那么意味着，最终的回文串可以表示为 $S+T+K$ 的形式，其中 $S=rev(K)$，$K$ 代表的就是 $t$ 的前 $k$ 个字符，而 $T$ 是一个回文串，其中 $S,T$ 是从 $s$ 的 $[i,j]$ 区间拆分出来的。  

考虑在字符串 $s$ 里枚举 $T$ 的第一个字符的位置 $x$，现在为了计算答案，需要以下信息：  
- 有多少个回文串以 $x$ 作为左端点？记为 $p$。  
- $s$ 的前 $x-1$ 个元素反过来，和 $K$ 的最长公共前缀是多少？记为 $q$。  

然后，可以算出当前的答案就是 $pq$，对于每个 $x$ 累计一遍，就是最终的答案。  

为了计算 $p$，可以使用 manacher 算法求出每个点作为中心点对应的最大回文串，设某个点作为中心的最大回文串是 $[l,r]$，当前点在 $mid$，那么 $[l,mid]$ 的所有点都可以作为当前点为中心的回文串的左端点，差分一下，$O(n)$ 复杂度就可以完成预处理。  

为了计算 $q$，考虑构造字符串 $t+\#+rev(s)$，然后用 Z 函数预处理这个字符串的每个后缀和自身的最长公共前缀，从前到后第 $i$ 个后缀记为 $z_i$，那么 $q=z_{n+m+1-(i-1)+1}=z_{n+m-i+3}$。    


```cpp
#include <bits/stdc++.h>
using namespace std;
#define FOR(i,a,b) for(auto i=(a);i<=(b);i++)
#define REP(i,a,b) for(auto i=(a);i>=(b);i--)
#define FORK(i,a,b,k) for(auto i=(a);i<=(b);i+=(k))
#define REPK(i,a,b,k) for(auto i=(a);i>=(b);i-=(k))
#define pb push_back
#define mkpr make_pair
typedef long long ll;
typedef pair<int,int> pii;
typedef pair<ll,ll> pll;
typedef vector<int> vi;
template<class T>
void ckmx(T& a,T b){
    a=max(a,b);
}
template<class T>
void ckmn(T& a,T b){
    a=min(a,b);
}
template<class T>
T gcd(T a,T b){
    return !b?a:gcd(b,a%b);
}
template<class T>
T lcm(T a,T b){
    return a/gcd(a,b)*b;
}
#define gc getchar()
#define eb emplace_back
#define pc putchar
#define ep empty()
#define fi first
#define se second
#define pln pc('\n');
#define islower(ch) (ch>='a'&&ch<='z')
#define isupper(ch) (ch>='A'&&ch<='Z')
#define isalpha(ch) (islower(ch)||isupper(ch))
template<class T>
void wrint(T x){
    if(x<0){
        x=-x;
        pc('-');
    }
    if(x>=10){
        wrint(x/10);
    }
    pc(x%10^48);
}
template<class T>
void wrintln(T x){
    wrint(x);
    pln
}
template<class T>
void read(T& x){
    x=0;
    int f=1;
    char ch=gc;
    while(!isdigit(ch)){
        if(ch=='-')f=-1;
        ch=gc;
    }
    while(isdigit(ch)){
        x=(x<<1)+(x<<3)+(ch^48);
        ch=gc;
    }
    x*=f;
}
void ioopti(){
    ios::sync_with_stdio(0);
    cin.tie(0);
}
typedef __int128 sll;
const sll mod=sll(1e18)+1729,base=998244353;
const int maxn=1e6+5;
int n;
char s[maxn],t[maxn],revs[maxn],zs[maxn*2];
int z[maxn*2],lenzs;
int m;
int cnt[maxn];// 当前点作为多少个回文串的左端点
char ms[maxn*2];
int d[maxn*2];

void calclcp(){
    FOR(i,1,m)zs[++lenzs]=t[i];
    zs[++lenzs]='#';
    FOR(i,1,n)zs[++lenzs]=revs[i];
    int l=1,r=0;
    FOR(i,2,lenzs){
        if(r>=i){
            z[i]=min(z[i-l+1],r-i+1);
        }
        while(i+z[i]<=lenzs&&zs[z[i]+1]==zs[i+z[i]])z[i]++;
        if(i+z[i]-1>r){
            l=i,r=i+z[i]-1;
        }
    }
}
void calccnt(){
    int len=0;
    {
        ms[++len]='@';
        ms[++len]='#';
        FOR(i,1,n){
            ms[++len]=s[i];
            ms[++len]='#';
        }
        ms[++len]='&';
    }
    {
        int l=1,r=0;
        FOR(i,1,len){
            if(r>=i){
                d[i]=min(r-i+1,d[l+r-i]);
            }
            while(i-d[i]>=1&&i+d[i]<=len&&ms[i-d[i]]==ms[i+d[i]])d[i]++;
            if(i+d[i]-1>r){
                r=i+d[i]-1;
                l=i-d[i]+1;
            }
        }
        FOR(i,1,n){
            int rad=d[1+2*i]/2;
            cnt[i-rad+1]++;
            cnt[i+1]--;
        }
        FOR(i,1,n-1){
            int rad=(d[2+2*i]-1)/2;
            if(rad>0){
                cnt[i-rad+1]++;
                cnt[i+1]--;
            }
        }
    }
    FOR(i,1,n){
        cnt[i]+=cnt[i-1];
    }
}
void solve(int id_of_test){
	scanf("%s",s+1);
    n=strlen(s+1);
    FOR(i,1,n)revs[i]=s[i];
    reverse(revs+1,revs+n+1);
    scanf("%s",t+1);
    m=strlen(t+1);
    calclcp();
    calccnt();
    ll ans=0;
    FOR(i,2,n){
        // i 点作为回文串的起点
        ans+=(ll)z[n+m+1-(i-1)+1]*cnt[i];
    }
    printf("%lld\n",ans);
}
int main()
{
	int T;
	T=1;
	FOR(_,1,T){
		solve(_);
	}
	return 0;
}
/*
1. 对题意的理解能否和样例对的上？  
2. 每一步操作，能否和自己的想法对应上？  
3. 每一步操作的正确性是否有保证？  
4. 是否考虑到了所有的 case？特别是极限数据。
5. 变量的数据类型是否与其值域匹配？
6. 时间复杂度有保证吗？
7. 空间多少 MB？  
*/
```
