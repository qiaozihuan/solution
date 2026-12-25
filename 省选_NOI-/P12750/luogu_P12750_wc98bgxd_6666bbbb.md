考虑数位 dp，令 $f_{i,j,p}$ 表示共 $i$ 位，数字和为 $j$，模 $m$ 余 $p$ 的整数数量，则 $$f_{i,j,p}=\sum_{w=0}^{9} f_{i-1,j-w,(p-10^i) \bmod m}$$，由于 $k \le 10^{18}$，故令 $ \min{f_{i,j,p},10^{18} } \to f_{i,j,p}$。

接下来求答案的位数 $len$，枚举位数 $l$ 与首位 $1 \le w \le 9$，令 $mod=-w \cdot 10^{l-1} \bmod m,cnt=f_{l,s-w,mod}$，若 $k>cnt$，令 $k \gets k-cnt$，否则 $l \gets len$。

再用贪心从高到低逐位确定答案的第 $i$ 位 $ans_i$，使 $ans_i$ 尽可能大。记录 $sum,mod$ 表示此时数位和与模 $m$ 的余数，枚举 $0 \le w \le 9$，令 $newmod=(10mod+w)\mod m,cnt=f_{i,s-sum-w,newmod}$，若 $k>cnt$，则令 $k \gets k-cnt$，否则 $w$ 就是这一位的答案 $ans_i \gets w,sum \gets sum+w,mod \gets newmod$。

然而这样做的空间复杂度为 $O(sm \times maxlen)$， $f$ 数组就要约 400MB 的空间，需要优化。显然可以滚动数组，但如果每算一位就重算 $f$ 会 TLE。使用折中的方案，每隔 $L$ 位记录一个检查点，每次算出两个检查点间的 $f$ 再统一求出这些位的答案。时间复杂度仍为 $O(sm \times maxlen+q\times maxlen)$，空间优化为 $O(sm \times (\frac{maxlen}{L}+L))$，在 $L=\sqrt{maxlen}$ 时取最小值。

AC code：
``` cpp
#include<bits/stdc++.h>
using namespace std;

#define ll long long
const int N=5e2+5,L=15,Q=1e6+5;const ll inf=1e18;
int s,m,q,p=1,maxq,pw[210],sum[Q],mod[Q],len[Q],rlen[Q],flag[Q];
ll f[N][N][2],g[N][N][15],h[N][N][L];
pair <ll,int> qu[Q];vector <char> ans[Q];

signed main(){
	ios::sync_with_stdio(0);cin.tie(0);
	cin>>s>>m>>q;f[0][0][0]=pw[0]=1;
	memset(len,-1,sizeof(len));
	for(int i=1;i<=209;i++) pw[i]=pw[i-1]*10%m;
	for(int i=1;i<=q;i++) cin>>qu[i].first,qu[i].second=i;
	sort(qu+1,qu+1+q);
	for(int j=0;j<200;j++){
		for(int i=p;i<=q;i++){
			ll cnt=0;
			for(int w=1;w<=9;w++){
				if(w>s) continue;
				cnt+=f[s-w][(m-w*pw[j]%m)%m][j&1];
				cnt=min(cnt,inf+1);
			}
			if(qu[i].first>cnt) qu[i].first-=cnt;
			else len[i]=j+1,rlen[qu[i].second]=len[i],p=i+1,ans[qu[i].second].resize(len[i]);
		}
		for(int i=0;i<=s;i++)
			for(int k=0;k<m;k++)
				f[i][k][(j&1)^1]=0;
		for(int i=0;i<=s;i++)
			for(int k=0;k<m;k++){
				if(j%L==0) g[i][k][j/L]=f[i][k][j&1];
				for(int w=0;w<=9;w++){
					if(i+w>s) continue;
					f[i+w][(k+w*pw[j])%m][(j&1)^1]+=f[i][k][j&1];
					f[i+w][(k+w*pw[j])%m][(j&1)^1]=min(f[i+w][(k+w*pw[j])%m][(j^1)&1],inf+1);
		 		}
			}
	}
	maxq=q;for(int i=1;i<=q;i++) if(len[i]==-1){
		for(int j=i;j<=q;j++) flag[qu[j].second]=1;maxq=i-1;break;
	}p=maxq;
	for(int l=200/L;l>=0;l--){
		memset(h,0,sizeof(h));
		for(int i=0;i<=s;i++)
			for(int k=0;k<m;k++)
				h[i][k][0]=g[i][k][l];
		for(int j=0;j<L-1;j++)
			for(int i=0;i<=s;i++)
				for(int k=0;k<m;k++)
					for(int w=0;w<=9;w++){
						if(i+w>s) continue;
						h[i+w][(w*pw[l*L+j]+k)%m][j+1]+=h[i][k][j];
						h[i+w][(w*pw[l*L+j]+k)%m][j+1]=min(h[i+w][(w*pw[l*L+j]+k)%m][j+1],inf+1);
					}
		while(p>0&&len[--p]>=l*L);
		for(int i=p+1;i<=maxq;i++)
			for(int j=min(len[i]-1,(l+1)*L-1);j>=l*L;j--)
				for(int w=0;w<=9;w++){
					if(j==len[i]-1&&w==0) continue;if(s<sum[i]+w) break;int ln=j-l*L;
					ll cnt=h[s-sum[i]-w][(m-((mod[i]*10+w))*pw[j]%m)%m][ln];
					if(qu[i].first>cnt) qu[i].first-=cnt;
					else {ans[qu[i].second][j]='0'+w;sum[i]+=w;mod[i]=(mod[i]*10+w)%m;break;}
				}
	}
	for(int i=1;i<=q;i++){
  		if(!flag[i]) for(int j=rlen[i]-1;j>=0;j--) cout<<ans[i][j];
		else cout<<"NIE";cout<<"\n";
	}
	return 0;
}
```
