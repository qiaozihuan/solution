纯模拟题。考虑字符串本质：要求字符串前缀，后缀和按顺序出现的子串。

如果所有字符串带 `*` 那么比较前后缀即可；

否则不带 `*` 的肯定是原串，首先不带 `*` 的全相同，然后带 `*` 的判断前后缀和子串（直接 KMP 贪心即可）。

小~~惊喜~~：KMP 的子串要包含前后缀，不然前后缀重叠（`A*A A`）可能炸。
:::success[code]
史，巨难写。
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=1e5+10,M=1e7+10;
string p,q[N]; bitset<N> vs;
ll t,n,l[N],x[M],P,k;
ll pd(ll i,ll j,ll k){
	if(k<1||k>P) return 1;//`
	if(p[k]<'0') p[k]=q[i][j];
    return q[i][j]!=p[k];
}
ll kmp(ll b,ll t){
	ll r=t; x[t]=0;
	for(ll i=t+1;i<=l[b]&&q[b][i]!='*';i++){
		x[i]=x[i-1],r=i;
		while(x[i]&&q[b][x[i]+1]!=q[b][i])
		x[i]=x[x[i]]; if(x[i]) x[i]++;
		else if(q[b][t]==q[b][i]) x[i]=t;
	}
	ll j=0;
	for(;;k++){
		if(k>P) return -2;
		while(j&&q[b][j+1]!=p[k]) j=x[j];
		if(!j) j+=(q[b][t]==p[k])*t;
		else j++; if(j==r) break;//lb
	}
	return r+1;
}
int main(){
    scanf("%lld",&t);
    while(t--){
        scanf("%lld",&n),vs=0;
        bool f=0,g=0; P=0;
        for(ll i=1;i<=n;i++){
        	cin>>q[i],q[i]=" "+q[i];
        	l[i]=q[i].length()-1;
            P=max(P,l[i]);
            for(ll j=1;j<=l[i];j++)
            vs[i]=vs[i]|q[i][j]=='*';
            if(vs[i]||g) continue;
            if(!f) f=1,p=q[i];
            else if(p!=q[i]) g=1;
        }
        if(!f) p="",p.resize(P*=2);
        else P=p.length()-1;//+
    	for(ll i=1;i<=n&&!g;i++){
            if(!vs[i]) continue;
            for(ll j=1;q[i][j]!='*';j++)
            g|=pd(i,j,j);
            for(ll j=l[i];q[i][j]!='*';j--)
            g|=pd(i,j,j-l[i]+P); k=0;
            if(!f) continue;
            for(ll j=1;j<=l[i];){
            	while(j<=l[i]&&q[i][j]=='*')
				j++;
				if(j>l[i]) break;
                k++,j=kmp(i,j)+1;
                if(j<0){g=1; break;}
            }
        }
        if(g) printf("N\n");
        else printf("Y\n");
    }
    return 0;
}
:::
