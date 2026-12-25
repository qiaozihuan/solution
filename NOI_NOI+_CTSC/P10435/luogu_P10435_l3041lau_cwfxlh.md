## [P10435 [JOISC 2024] 有趣的家庭菜园 5 (Day2)](https://www.luogu.com.cn/problem/P10435)   

首先二分答案。    

不妨令颜色连续的是 B 类花盆，枚举第一个 B 类花盆的位置 $x$，分别将 $[x,x+n-1]$ 的花拿出来匹配 B 类花盆，剩余的匹配 C 类花盆。根据 exchange argument，花盆大小越大，匹配的花越大。于是将其排序，然后看能否匹配即可判定。    

以上做法复杂度过高，考虑优化判定的过程。将 B 类花盆和 C 类花盆排序，对于一朵花 $a_i$ 而言，能与它匹配的 B 类花盆是一段区间 $[l,r]$（C 类花盆同理），如果 $i\in[x,x+n-1]$，$i$ 被选作 B 类花盆，那么大小小于 $a_i$ 的花的数量要在 $[l-1,r-1]$ 内，发现加上这个限制后，合法的 $x$ 是一段区间。C 类花盆的限制也是类似的。   

那么我们枚举 $x$，$[x,x+n-1]$ 内的花是 B 类限制，其余的是 C 类限制，需要查询若干区间内区间的交，分别维护 $l$ 的最大值与 $r$ 的最小值。记得交换 BC 再做一遍。复杂度 $O(n\log V)$。   

代码：   

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,a[600003],b[300003],c[300003],lft,rgt,mid,ans;
class ST_Table{
	public:
		int val[600003],fff;
		int pre1[600003],pre2[600003],suf1[600003],suf2[600003];
		void _init(int _fff){
			fff=_fff;
			for(int i=1;i<=n*2;i++)val[i]=-10000000;
			return;
		}
		void modify(int wz,int v){
			val[wz]=max(val[wz],v*fff);
			return;
		}
		void build(){
			pre1[0]=pre2[n]=suf1[n+1]=suf2[2*n+1]=-10000000;
			for(int i=1;i<=n;i++)pre1[i]=max(pre1[i-1],val[i]);
			for(int i=n;i;i--)suf1[i]=max(suf1[i+1],val[i]);
			for(int i=n+1;i<=2*n;i++)pre2[i]=max(pre2[i-1],val[i]);
			for(int i=2*n;i>n;i--)suf2[i]=max(suf2[i+1],val[i]);
			return;
		}
		int Query(int l,int r){
			if(l>r)return fff*-10000000;
			if(l==1){
				if(r<=n)return fff*pre1[r];
				return fff*max(pre2[r],pre1[n]);
			}
			if(r==2*n){
				if(l>n)return fff*suf2[l];
				return fff*max(suf1[l],suf2[n+1]);
			}
			return fff*max(suf1[l],pre2[r]);
		}
}Bl,Br,Cl,Cr;
int sl,sr;
void upd(int l,int r){
	l=max(l,1);r=min(r,n+1);
	if(l>r)return;
	if(sl>sr){sl=l;sr=r;return;}
	sl=min(sl,l);sr=max(sr,r);
	return;
}
bool chk(){
	Bl._init(1);Br._init(-1);Cl._init(1);Cr._init(-1);
	int posB1=1,posB2=0,posC1=1,posC2=0;
	for(int i=1,j=2*n+1;i<=n;i++){
		while(j-1>n&&a[j-1]<a[i])j--;
		while(posB1<=n&&b[posB1]<a[i]-mid)posB1++;
		while(posC1<=n&&c[posC1]<a[i]-mid)posC1++;
		while(posB2+1<=n&&b[posB2+1]<=a[i]+mid)posB2++;
		while(posC2+1<=n&&c[posC2+1]<=a[i]+mid)posC2++;
		
		pair<int,int>p=make_pair(posB1,posB2);
		sl=1;sr=0;
		if(i+(2*n-j+1)>=p.first&&i+(2*n-j+1)<=p.second)upd(i+1,j-n);
		if(i<=p.second)upd(max(n-(p.second-i)+1,max(i+1,j-n+1)),n-(p.first-i)+1);
		if(p.first>p.second){sl=1;sr=0;}
		Bl.modify(i,sl);Br.modify(i,sr);
		
		p=make_pair(posC1,posC2);
		sl=1;sr=0;
		if(n-(j-i-1)>=p.first&&n-(j-i-1)<=p.second)upd(j-n+1,i);
		upd(i-p.second+1,min(i-p.first+1,min(j-n,i)));
		if(p.first>p.second){sl=1;sr=0;}
		Cl.modify(i,sl);Cr.modify(i,sr);
	}
	posB1=1,posB2=0,posC1=1,posC2=0;
	for(int i=2*n,j=0;i>n;i--){
		while(j+1<=n&&a[j+1]<=a[i])j++;
		while(posB1<=n&&b[posB1]<a[i]-mid)posB1++;
		while(posC1<=n&&c[posC1]<a[i]-mid)posC1++;
		while(posB2+1<=n&&b[posB2+1]<=a[i]+mid)posB2++;
		while(posC2+1<=n&&c[posC2+1]<=a[i]+mid)posC2++;
		
		pair<int,int>p=make_pair(posB1,posB2);
		sl=1;sr=0;
		if((2*n-i+1)+j>=p.first&&(2*n-i+1)+j<=p.second)upd(j+1,i-n);
		if(2*n-i+1<=p.second)upd((p.first-(2*n-i+1))+1,min(p.second-(2*n-i+1)+1,min(j,i-n)));
		if(p.first>p.second){sl=1;sr=0;}
		Bl.modify(i,sl);Br.modify(i,sr);
		
		p=make_pair(posC1,posC2);
		sl=1;sr=0;
		if(n-(i-j-1)>=p.first&&n-(i-j-1)<=p.second)upd(i-n+1,j);
		upd(max((i+p.first-1-n+1),max(i-n+1,j+1)),(i+p.second-1-n+1));
		if(p.first>p.second){sl=1;sr=0;}
		Cl.modify(i,sl);Cr.modify(i,sr);
	}
	Bl.build();Br.build();Cl.build();Cr.build();
	for(int i=1;i<=n+1;i++){
		if(Bl.Query(1,i-1)>i||Bl.Query(i+n,n*2)>i)continue;
		if(Cl.Query(i,i+n-1)>i||Cr.Query(i,i+n-1)<i)continue;
		if(Br.Query(1,i-1)<i||Br.Query(i+n,n*2)<i)continue;
		return true;
	}
	return false;
}
int sol(){
	lft=0;
	rgt=1000000000;
	while(lft<rgt){
		mid=((lft+rgt)/2);
		if(chk())rgt=mid;
		else lft=mid+1;
	}
	return lft;
}
int main(){
	ios::sync_with_stdio(false);
	cin>>n;
	for(int i=1;i<=n*2;i++)cin>>a[i];
	for(int i=1;i<=n;i++)cin>>b[i];
	for(int i=1;i<=n;i++)cin>>c[i];
	sort(b+1,b+n+1);sort(c+1,c+n+1);
	b[0]=c[0]=-10000000;
	ans=sol();
	for(int i=1;i<=n;i++)swap(b[i],c[i]);
	ans=min(ans,sol());
	cout<<ans;
	return 0;
}
```
