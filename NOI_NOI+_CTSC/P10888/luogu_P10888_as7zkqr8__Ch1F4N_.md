限制等价于对于任意 $a_{x,k} < a_{y,k}$ 均满足 $\sum_{j=1}^m a_{x,j} \times p_j \leq \sum_{j=1}^m a_{y,j} \times p_j$。

那么显然，想要取到最紧的限制，就要对于一组满足 $a_{x,k} < a_{y,k}$ 的 $x,y$ 把剩余的权重全部加在 $a_{x,l} - a_{y,l}$ 最大的 $l$ 上，于是推推式子可以得到 $\min(p_k) = \max(1 + \frac{a_{y,k} - a_{x,k}}{\min(a_{y,l} - a_{x,l})})$。

于是对于每个 $x,y$ 预处理出 $\min(a_{y,l} - a_{x,l})$ 的值即可做到 $O(m \times n^2)$ 预处理，$O(m \times n^2)$ 地求解答案。

考虑进一步地化简限制，真的有必要 $O(n^2)$ 地枚举 $x,y$ 吗？考虑到这是一个求解限制使得所有数保持原顺序的问题，所以实际上我们只需要让相邻的数保持相对顺序即可使得所有数保持顺序，具体地，实际上对于一个 $x$ 只需要要考虑最小的满足 $a_{y,k} > a_{x,k}$ 的所有 $y$ 即可。因为相邻的数有序后，可以通过归纳得到整个序列依然保持有序。

所以考虑枚举学科时将所有的 $a_{x,k}$ 离散化，再枚举另一种学科，求解当 $a_{x,k} = t$ 时的 $\max(a_{x,l})$ 与 $\min(a_{x,l})$，然后枚举离散化后相邻的值计算贡献即可。

这么做时间复杂度是 $O(n \times m^2 + n \times m \log n)$ 的，考虑在 $n \leq \sqrt{n \times m}$ 时跑上一种算法，否则跑这种算法即可做到 $O(n \times m \sqrt{n \times m} + n \times m \log n)$。


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int warma = 320;
const int maxn = 1e5+114;
const int mod = 998244353;
int n,m;
vector<int> a[maxn];
int Min[warma+1][warma+1];
int qpow(int a,int b){
	if(b==0) return 1;
	if(b==1) return a;
	int res=qpow(a,b/2);
	res=res*res%mod;
	if(b%2==1) res=res*a%mod;
	return res;
}
//n<=warma
void init(){
	for(int x=1;x<=n;x++){
		for(int y=1;y<=n;y++){
			if(x!=y) Min[x][y]=INT_MAX;
		}
	}
	for(int k=1;k<=m;k++){
		for(int x=1;x<=n;x++){
			for(int y=1;y<=n;y++){
				if(a[x][k]>a[y][k]){
					if(a[y][k]-a[x][k]<=Min[x][y]){
						Min[x][y]=a[y][k]-a[x][k];
					}
				}
			}
		}
	}
}
int ans1(int k){
	int ansa=0,ansb=1;//ansa/ansb
	for(int x=1;x<=n;x++){
		for(int y=1;y<=n;y++){
			if(a[x][k]<a[y][k]){
				if(Min[x][y]!=INT_MAX){
					int B=-Min[x][y];
					int A=B+a[y][k]-a[x][k];
					// B/A >= ansa/ansb
					//B*ansb>=ansa*A
					if(B*ansb>=ansa*A) ansa=B,ansb=A;
				}
			}
		}
	}
	return ansa%mod*qpow(ansb%mod,mod-2)%mod;
}
//n>warma
int p[maxn];
int now;
bool cmp(int x,int y){
	return a[x][now]<a[y][now];
}
//按照第 now 科升序排序的结果
int Mx[maxn],Mi[maxn];//其余学科最大 /最小
int tot,lsh[maxn];
int ans2(int k){
    for(int i=1;i<=n;i++) p[i]=i;
    now=k;
    sort(p+1,p+n+1,cmp);
    int ansa=0,ansb=1;
    for(int k1=1;k1<=m;k1++){
        if(k1==k) continue;
        for(int i=1;i<=n;i++) Mx[i]=-INT_MAX,Mi[i]=INT_MAX;
        tot=0;
        for(int i=1;i<=n;i++){
            if(i==1||a[p[i]][k]!=a[p[i-1]][k]) tot++,lsh[tot]=a[p[i]][k];
            //贡献到 tot 上
            Mx[tot]=max(Mx[tot],a[p[i]][k1]);
            Mi[tot]=min(Mi[tot],a[p[i]][k1]);
        }
        for(int i=1;i<tot;i++){
            //比较 i i+1
            if(Mx[i]>Mi[i+1]){
                int B=-(Mi[i+1]-Mx[i]);
                int A=B+lsh[i+1]-lsh[i];
                if(B*ansb>=ansa*A) ansa=B,ansb=A;
            }
        }
    }
    return ansa%mod*qpow(ansb%mod,mod-2)%mod;
}
void work(){
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		a[i].clear();
		a[i].push_back(0);
		for(int j=1;j<=m;j++){
			int x;
			cin>>x;
			a[i].push_back(x);
		}
	}
	if(n<=warma){
        init();
        for(int i=1;i<=m;i++) cout<<ans1(i)<<'\n';
	}
    else{
        for(int i=1;i<=m;i++) cout<<ans2(i)<<'\n';
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
	int T;
	cin>>T;
	while(T--) work();
	return 0;
}
/*
1
4 4
4 2 4 3
1 3 1 2
1 2 4 2
4 2 4 3
*/

```
