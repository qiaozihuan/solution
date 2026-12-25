因为我不会神秘 dp，所以我用模拟退火过了这道题。

发现计算一种情况的答案非常简单，贪心+二分即可。


进一步发现，对于选择的一个序列，如果修改其中一个位置到相邻位置，答案变化非常小，为 $O(1)$ 级别，这一点可以感性理解。

然后就可以模拟退火了，循环修改每个位置，多调一下参数就能过。

[AC 记录](https://www.luogu.com.cn/record/296669692)

**update：**
![](https://cdn.luogu.com.cn/upload/image_hosting/juc8dgm4.png)
```cpp
#include<bits/stdc++.h>
using namespace std;
int n;
int a[51],mp[51];
int ans;
int b[51];
int getans(){
	int out=0;
	for(int i=1;i<=n;i++){
		int w=upper_bound(b+1,b+out+1,mp[i])-b;
		b[w]=mp[i];
		out=max(out,w);
	} return out;
}
#define eps 1e-9
double T=1,dn=0.999999;
mt19937 rnd(time(0));
vector<int> wz,lw;
bool v[51];
void fi(int x){
    T=1;
	wz.clear(),memset(v,0,sizeof v);
	for(int i=1;i<=x;i++)wz.push_back(i),v[i]=1;
	int las=0;
	for(int i=1;i<=120000;i++,T*=dn){
		int nex=i%x;
		int lz=1,rz=n;
		lz=max(lz,wz[nex]-int(ceil(double(wz[nex]-1)*T)));
		rz=min(rz,wz[nex]+int(ceil(double(n-wz[nex])*T)));
		int nez=rnd()%(rz-lz+1)+lz;
		
		if(v[nez])continue;
		lw=wz;
		lw[nex]=nez;
		sort(lw.begin(),lw.end());
		for(int j=1;j<=n;j++)mp[j]=a[j];
		for(int j=0;j<lw.size()/2;j++){
			swap(mp[lw[j]],mp[lw[lw.size()-j-1]]);
		}
		int nows=getans();
		ans=max(ans,nows);
		if(nows>las){
			swap(v[wz[nex]],v[nez]);
			wz[nex]=nez;
			sort(wz.begin(),wz.end());
			las=nows;
		}else if(rnd()%1000<int(1000.0/log2(i))){
			swap(v[wz[nex]],v[nez]);
			wz[nex]=nez;
			sort(wz.begin(),wz.end());
			las=nows;
		}
	}
}
int main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
    fi(1);
	for(int i=2;i<=n;i+=2)fi(i);
	cout<<ans;
	return 0;
} 
```
