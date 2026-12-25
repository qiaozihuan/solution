直接考虑二分，询问次数 $n\log n$。

考虑一个数的询问长度依次是 $\frac{n}{2},\frac{n}{4}\dots$，然后每次询问只用这么一点很浪费，考虑每次问 $\log n$ 次就能做到 $n$ 次询问，那么把第 $i$ 个数的第 $j$ 次询问扔到第 $i+j$ 次询问处，如果不存在 $i+j$ 次询问就随便扔一下，然后现在每个询问都拥有长度为 $\frac{n}{2},\frac{n}{4}\dots$ 的询问一共 $\log n$ 个，那么长为 $\frac{n}{2^x}$ 的问 $2^{x-1}$ 遍即可区分这些询问（表现在答案的每个二进制位上），并且每个询问长度为 $\frac{n}{2}$。

最终可以做到 $n$ 次询问，每次长度平均 $5n$，最长不超过 $10n$。

继续卡可以做到 $\frac{\log n}{\log n+1} \cdot n$ 次询问，平均长度不变。

对于较小的 $n$ 可能有边界，我直接特判写了暴力做法。

### Code
```
#include<bits/stdc++.h>
using namespace std;
int n,a[405];
int l[405],r[405],at[405],rec[405];
int x[8005],q[8005],cnt;
inline int qry(){
	cout<<"? "<<cnt<<" ";
	for(int i=1;i<=cnt;i++) cout<<" "<<x[i]<<" "<<q[i]<<" ";
	cout<<"\n",cout.flush();
	int ret; cin>>ret;
	return ret;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n; int lft=n,lgg=0;
	for(int i=1;i<=n;i++) l[i]=1,r[i]=n;
	if(n<=40){
		int pos=1;
		while(lft){
			cnt=0; int ned=0,rol=n;
			while(rol){
				while(rol&&l[pos]==r[pos]) pos=pos%n+1,rol--;
				if(rol==0) break;
				int mid=(l[pos]+r[pos])/2;
				if((mid-l[pos]+1)*(1<<ned)+cnt>20*n) break;
				for(int p=1;p<=(1<<ned);p++){
					for(int i=l[pos];i<=mid;i++) x[++cnt]=i,q[cnt]=pos;
				}
				rec[++ned]=pos,pos=pos%n+1,rol--;
			}
			int mask=qry();
			for(int i=1;i<=ned;i++){
				int pos=rec[i];
				if((mask>>(i-1))&1) r[pos]=(l[pos]+r[pos])/2;
				else l[pos]=(l[pos]+r[pos])/2+1;
				if(l[pos]==r[pos]) lft--,a[l[pos]]=pos;
			}
		}
		cout<<"! ";
		for(int i=1;i<=n;i++) cout<<a[i]<<" ";
		return 0;
	}
	while((1<<lgg)<=n) lgg++;
	int m=lgg-1,pos=n-m+1,p=0;
	for(int i=1;i<=n;i++){
		cnt=0;
		if(p==lgg) pos++,p=0;
		if(pos<=n){
			for(int j=1;j<=n;j++){
				if((j>>p)&1) x[++cnt]=j,q[cnt]=pos;
			}
		}
		int ned=0;
		for(int j=min(i,n-m);j>=max(1,min(i,n-m)-9);j--){
			int mid=(l[j]+r[j])/2; ned++;
			for(int k=l[j];k<=mid;k++){
				for(int lp=1;lp<=(1<<ned);lp++) x[++cnt]=k,q[cnt]=j;
			}
		}
		int mask=qry();
		if(pos<=n) at[pos]|=(1<<p)*(mask&1),p++;
		for(int j=min(i,n-m);j>=max(1,min(i,n-m)-9);j--){
			int tmp=min(i,n-m)-j+1;
			if((mask>>tmp)&1) r[j]=(l[j]+r[j])/2;
			else l[j]=(l[j]+r[j])/2+1;
			if(l[j]==r[j]) at[j]=l[j];
		}
	}
	for(int i=1;i<=n;i++){
		if(l[i]==r[i]) at[i]=l[i];
		a[at[i]]=i;
	}
	cout<<"! ";
	for(int i=1;i<=n;i++) cout<<a[i]<<" ";
	return 0;
}
```
