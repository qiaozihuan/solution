被放在 NOIP 模拟赛的 T3。  
## 思路
### 80pts
操作很奇怪。但我们发现，如果我们已经把前 $k$ 个数做到正确位置了，那么在让他们操作就没有意义。  
于是我们考虑逐个考虑，每次都尝试把他扔到原位。发现一次可以走一半，所以单次次数为 $O(\log n)$ 的。总共 $O(n\log n)$ 次，精确一点 $O(\log(n!))$ 次。  
子任务 4 需要 $3\times10^4$ 次。
### 80pts code
```cpp line-numbers
#include<bits/stdc++.h>
#define ll long long
#define pii pair<ll,ll>
using namespace std;

ll min(ll a,ll b){return (a<b?a:b);}
ll max(ll a,ll b){return (a>b?a:b);}

ll n,p[3005],pos; 
ll temp[3005],idk;
vector<pii> cz;
void exch(ll l,ll r){
	for(int i=l;i<=r;i++){
		temp[i]=p[i];
	}
	ll qaq=(l+r+1)/2;
	for(int i=1;l+(i-1)/2<qaq;i+=2){
		p[l+(i-1)/2]=temp[l+i];
		p[qaq+(i-1)/2]=temp[l+i-1];
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
//	freopen("sort.in","r",stdin);
//	freopen("sort.out","w",stdout);
	srand(time(0));
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>p[i];
	}
	for(int i=n;i>=2;i--){
		for(pos=i;pos>=1;pos--){
			if(p[pos]==i)break;
		}
		for(;pos!=i;){
			idk=min((rand()%pos+1)/2*2+2+(pos%2),pos);
			cz.push_back({idk,i});
			exch(idk,i);
			pos=(pos+i+1)/2;
		}
	}
	cout<<cz.size()<<'\n';
	for(auto pi:cz){
		cout<<pi.first<<' '<<pi.second<<'\n';
	}
	return 0;
}
//514362
//132546
```
### 100pts
神仙操作。  
发现现在正着的操作有一个缺点，越到后面动得越少（后劲不足）。  
于是考虑反过来，从排过序的排列通过逆操作改为原序列。  
可以证明在随机数据下这个次数是线性的。大约在 $6000$ 次左右。
### 100pts code
由于次数是线性的，每次操作完可以暴力找到现在元素的位置，不是瓶颈，时间复杂度为 $O(n^2)$。
```cpp line-numbers
#include<bits/stdc++.h>
#define ll long long
#define pii pair<ll,ll>
using namespace std;

ll min(ll a,ll b){return (a<b?a:b);}
ll max(ll a,ll b){return (a>b?a:b);}

ll n,p[3005],ano[3005],temp[3005],t1,t2,pos;
vector<pii> cz;
void exch(ll l,ll r){
    for(int i=l;i<=r;i++){
        temp[i]=ano[i];
    }
    for(int i=1;i+l<=r;i+=2){
        ano[l+i-1]=temp[(l+r-1)/2+(i+1)/2];
        ano[l+i]=temp[(i+1)/2+l-1];
    }
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	srand(time(0));
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>p[i];
        ano[p[i]]=i;
	}
    for(int i=1;i<=100;i++){
        t1=rand()%n+1;t2=rand()%n+1;
        if(t1>t2)swap(t1,t2);
        cz.push_back({t1,t2});
        exch(t1,t2);
	}
    for(int i=n;i>=2;i--){
        for(pos=i;pos>=1;pos--){
            if(ano[pos]==i)break;
        }
        for(;pos!=i;){
            if(pos>=i/2+1){
                t1=pos*2-i+1;t2=i;
            }else{
                t1=1;t2=pos*2;
            }
            cz.push_back({t1,t2});
                exch(t1,t2);
                for(pos=i;pos>=1;pos--){
                    if(ano[pos]==i)break;
                }
        }
	}
    cout<<cz.size()<<'\n';
    for(int i=cz.size()-1;i>=0;i--){
        cout<<cz[i].first<<' '<<cz[i].second<<'\n';
    }
	return 0;
}
```
