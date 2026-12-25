搬运官方题解。

首先对整个序列询问两次，设其结果分别为 $Q',Q$，则 $Q$ 为原序列的最大子段和，$Q'$ 为原序列取反后的最大子段和。

若不存在 $\operatorname{sgn}(a_i)\operatorname{sgn}(a_j)<0$，则 $Q,Q'$ 中必有一个是 $0$，另一个则是 $\sum\lvert a_i\rvert$，符号也是好确定的。

那么依次将数取反即可得到 $\lvert a_i\rvert$，共用 $2+n-1=n+1$ 次询问。

于是考虑通过若干次询问使得不存在 $\operatorname{sgn}(a_i)\operatorname{sgn}(a_j)<0$，只需找到一个位置 $p$ 使得所有最大和子段都经过它即可向两边拓展解决，因为包含 $p$ 的非负数段之外的第一个数取反前后必有至少一次在最大和子段中，因此可以用 $n-1+2=n+1$ 次询问使所有数变成非负数。

首先要证明 $p$ 存在，对于当前的任意最大和子段，找到其两边的某个负数，那么将其取反后最大子段和一定变大且经过这个数，否则原子段和不是最大的。而负数一定存在，因此 $p$ 存在。

于是扫一遍找到某个位置使得其取反后最大子段和变大即可，共用 $n$ 次询问。

总计 $3n+2$ 次询问，但是注意到卡满上界时 $p=n$，那么让所有数变成正数时最右端不需要额外取反，因此上界取不到，至多 $3n+1$ 次询问。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define per(i,r,l) for(int i=(r);i>=(l);i--)
#define repll(i,l,r) for(ll i=(l);i<=(r);i++)
#define perll(i,r,l) for(ll i=(r);i>=(l);i--)
#define pb push_back
#define ins insert
#define clr clear
using namespace std;
namespace ax_by_c{
typedef long long ll;
const int N=1e3+5;
int n,z[N],Q,Q_,cur,a[N];
int query(int l,int r){
    printf("? %d %d\n",l,r);
    fflush(stdout);
    int res;
    scanf("%d",&res);
    z[l]*=-1;
    z[r+1]*=-1;
    return res;
}
void slv(){
    scanf("%d",&n);
    rep(i,0,n)z[i]=1;
    Q_=query(1,n),cur=Q=query(1,n);
    if(Q&&Q_){
        int p=-1;
        rep(i,1,n){
            int x;
            if(i==1)x=query(i,i);
            else x=query(i-1,i);
            if(x>Q){
                p=i,cur=x;
                break;
            }
        }
        assert(p!=-1);
        bool lst=0;
        per(i,p-1,1){
            int x;
            if(lst)x=query(i,i+1);
            else x=query(i,i);
            if(x<cur)lst=1;
            else lst=0,cur=x;
        }
        if(lst)query(1,1),lst=0;
        rep(i,p+1,n){
            int x;
            if(lst)x=query(i-1,i);
            else x=query(i,i);
            if(x<cur)lst=1;
            else lst=0,cur=x;
        }
        if(lst)query(n,n),lst=0;
    }
    if(!cur)cur=query(1,n);
    a[1]=cur;
    rep(i,2,n)a[i]=query(i-1,i-1);
    z[1]*=-1,z[n]*=-1;
    rep(i,1,n-1)a[i]-=a[i+1];
    rep(i,1,n)z[i]*=z[i-1];
    printf("! ");
    rep(i,1,n)printf("%d ",a[i]*z[i]);
    putchar('\n');
    fflush(stdout);
}
void main(){
	int T=1;
	// int csid=0;scanf("%d",&csid);
    scanf("%d",&T);
    while(T--)slv();
}
}
int main(){
	string __name="";
	if(__name!=""){
		freopen((__name+".in").c_str(),"r",stdin);
		freopen((__name+".out").c_str(),"w",stdout);
	}
	ax_by_c::main();
	return 0;
}
```
