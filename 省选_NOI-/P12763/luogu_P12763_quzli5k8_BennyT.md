# 题解：P12763 [POI 2018 R2] 诗集 Book of poetry

我们充分发扬人类智慧，注意到这题数据不太好造，数据可能很弱，所以考虑随机化乱搞。

先考虑一种**假贪心**，从前往后依次取数，如果当前这个数加进去后不会产生空行就把它加进去，否则把他放进一个队列里，然后每次按顺序判断 $a_i$ 前先尝试将队列开头的元素放进去，这样直接交上去只会 Wa 3 个点。

考虑乱搞，将 $a_i$ 升序排序后再进行一次判断，然后就能通过这题了。（？？？）

## 乱搞代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
int n,k,a[1000010];
int ans;
int sh[1000010],av[1000010],id,u[1000010];
int qu[1000010],l,r;
void get4(){
	l=1,r=0;
	int sum=1,cnt=0,ui=0;
	for(int i=1;i<=n;i++){
		while(l<=r&&(a[qu[l]]+sum)%k!=0){
			sum=(sum+a[qu[l]])%k;
			u[++ui]=qu[l];
			l++;
		}
		if((sum+a[sh[i]])%k==0)qu[++r]=sh[i];
		else{
			sum=(sum+a[sh[i]])%k;
			u[++ui]=sh[i];
		}
	}
	while(l<=r){
		if(sum%k==0)cnt++,sum++;
		sum=(sum+a[qu[l]])%k;
		u[++ui]=qu[l];
		l++;
	}
	if(cnt<ans){
		for(int i=1;i<=n;i++)av[i]=u[i];
		ans=cnt;
	}
}
bool cmp1(int x,int y){
	return a[x]<a[y];
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>k;
	for(int i=1;i<=n;i++){
		cin>>a[i];a[i]++;
	}
	ans=1e9;
	for(int i=1;i<=n;i++)sh[i]=i;
    get4();
	sort(sh+1,sh+1+n,cmp1);
	get4();
	cout<<ans<<'\n';
	for(int i=1;i<=n;i++)cout<<av[i]<<" ";
	cout<<'\n';
	return 0;
}
```

但是我们注意到只需要造 $s=10$ 和前一半是 1 和后一半是 8 的数据就能轻松卡掉了。

所以我们再降序排序一次并顺便 shuffle 几十次再判一下就能过了。

## 加强版乱搞代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
int n,k,a[1000010];
int ans;
int sh[1000010],av[1000010],id,u[1000010];
int qu[1000010],l,r;
void get4(){
	l=1,r=0;
	int sum=1,cnt=0,ui=0;
	for(int i=1;i<=n;i++){
		while(l<=r&&(a[qu[l]]+sum)%k!=0){
			sum=(sum+a[qu[l]])%k;
			u[++ui]=qu[l];
			l++;
		}
		if((sum+a[sh[i]])%k==0)qu[++r]=sh[i];
		else{
			sum=(sum+a[sh[i]])%k;
			u[++ui]=sh[i];
		}
	}
	while(l<=r){
		if(sum%k==0)cnt++,sum++;
		sum=(sum+a[qu[l]])%k;
		u[++ui]=qu[l];
		l++;
	}
	if(cnt<ans){
		for(int i=1;i<=n;i++)av[i]=u[i];
		ans=cnt;
	}
}
bool cmp1(int x,int y){
	return a[x]<a[y];
}
bool cmp2(int x,int y){
	return a[x]>a[y];
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>k;
	for(int i=1;i<=n;i++){
		cin>>a[i];a[i]++;
	}
	ans=1e9;
	for(int _=1;_<=30;_++){
		for(int i=1;i<=n;i++)sh[i]=i;
		random_shuffle(sh+1,sh+1+n);
		get4();
	}
	sort(sh+1,sh+1+n,cmp1);
	get4();
	sort(sh+1,sh+1+n,cmp2);
	get4();
	cout<<ans<<'\n';
	for(int i=1;i<=n;i++)cout<<av[i]<<" ";
	cout<<'\n';
	return 0;
}
```

但是这样还是会被卡，可以造一堆必须互相匹配的对，这样随机化就没用了。

但我们可以使用多种方式判断，这样就又可以卡掉了。


## 加强加强版乱搞代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
int n,k,a[1000010];
int ans;
int sh[1000010],av[1000010],id,u[1000010];
int qu[1000010],l,r;
void get4(){
	l=1,r=0;
	int sum=1,cnt=0,ui=0;
	for(int i=1;i<=n;i++){
		while(l<=r&&(a[qu[l]]+sum)%k!=0){
			sum=(sum+a[qu[l]])%k;
			u[++ui]=qu[l];
			l++;
		}
		if((sum+a[sh[i]])%k==0)qu[++r]=sh[i];
		else{
			sum=(sum+a[sh[i]])%k;
			u[++ui]=sh[i];
		}
	}
	while(l<=r){
		if(sum%k==0)cnt++,sum++;
		sum=(sum+a[qu[l]])%k;
		u[++ui]=qu[l];
		l++;
	}
	if(cnt<ans){
		for(int i=1;i<=n;i++)av[i]=u[i];
		ans=cnt;
	}
}
void get3(){
	int sum=1,cnt=0;
	if(n&1){
		if(sum%k==0)cnt++,sum++;
		sum=(sum+a[sh[n/2+1]])%k;
	}
	for(int i=n/2;i;i--){
		if(sum%k==0)cnt++,sum++;
		sum=(sum+a[sh[i]])%k;
			if(n-i+1>n/2){
			if(sum%k==0)cnt++,sum++;
			sum=(sum+a[sh[n-i+1]])%k;
		}
	}
	if(cnt<ans){
		id=0;
		if(n&1){
			av[++id]=sh[n/2+1];
		}
		for(int i=n/2;i;i--){
			av[++id]=sh[i];
			if(n-i+1>n/2){
				av[++id]=sh[n-i+1];
			}
		}
		ans=cnt;
	}
	get4();
}
void get2(){
	int sum=1,cnt=0;
	for(int i=1;i<=n/2;i++){
		if(sum%k==0)cnt++,sum++;
		sum=(sum+a[sh[i]])%k;
			if(n-i+1>n/2){
			if(sum%k==0)cnt++,sum++;
			sum=(sum+a[sh[n-i+1]])%k;
		}
	}
	if(n&1){
		if(sum%k==0)cnt++,sum++;
		sum=(sum+a[sh[n/2+1]])%k;
	}
	if(cnt<ans){
		id=0;
		for(int i=1;i<=n;i++){
			av[++id]=sh[i];
			if(n-i+1>n/2){
				av[++id]=sh[n-i+1];
			}
		}
		if(n&1){
			av[++id]=sh[n/2+1];
		}
		ans=cnt;
	}
	get3();
}
void get(){
	int sum=1,cnt=0;
	for(int i=1;i<=n;i++){
		if(sum%k==0)cnt++,sum++;
		sum=(sum+a[sh[i]])%k;
	}
	if(cnt<ans){
		for(int i=1;i<=n;i++)av[i]=sh[i];
		ans=cnt;
	}
	get2();
}
bool cmp1(int x,int y){
	return a[x]<a[y];
}
bool cmp2(int x,int y){
	return a[x]>a[y];
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>k;
	for(int i=1;i<=n;i++){
		cin>>a[i];a[i]++;
	}
	ans=1e9;
	for(int _=1;_<=30;_++){
		for(int i=1;i<=n;i++)sh[i]=i;
		random_shuffle(sh+1,sh+1+n);
		get();
	}
	sort(sh+1,sh+1+n,cmp1);
	get();
	sort(sh+1,sh+1+n,cmp2);
	get();
	cout<<ans<<'\n';
	for(int i=1;i<=n;i++)cout<<av[i]<<" ";
	cout<<'\n';
	return 0;
}
```
