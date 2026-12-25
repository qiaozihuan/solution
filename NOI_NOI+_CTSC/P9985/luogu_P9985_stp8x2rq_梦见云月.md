🏀

首先对 $A/B$ 排序。

考虑这样一个 $\texttt{dp}$，设 $f_{i,j,k}$ 表示处理了前 $i$ 个 $A$，前 $j$ 个 $B$，最新进行操作的是 $A/B$。我们可以把整个过程划分为若干个连续 $A/B$ 段。

那么考虑如何转移，首先你要保证这个状态合法，这个是容易 $\texttt{check}$ 的。

接下来，你会发现正着做是困难的，因为你很难维护当前最后一个被推到了了什么时间，转移过程没那么好做，所以我们考虑倒着处理。此时 $f_{i,j,k}$ 对应的值表示的就是后缀的延迟总时间。

$A/B$ 是对称的，我们以 $A$ 为例子，那么对于当前一个 $f_{i,j,0}$，如果下一个是 $f_{i+1,j,0}$，因为有序，所以不会产生延迟。

如果下一个是 $f_{i,j+1,1}$，那么此时就要考虑 $B_{j+1}$ 和 $A_i$ 之间的相对差是否有 $t$，如果有那自然可以直接更新，如果没有，此时就会产生延迟，需要进行计算。

如何计算呢？考虑把所有不到当前 $\text{lim}$ 的元素都推到 $\text{lim}$ 计入贡献，然后考虑后续换向是否会继续影响，不断处理即可。

这样看似乎是 $O(n^3)$ 根本过不去，但是我们注意到，对于固定的 $i$，每次推迟的 $lim$ 是一定的，值会随着 $j$ 的变化进行变化，这样我们就不用反复处理了，只需要把后续状态加入已有状态就可以了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int inf=1e18;
vector<int>a;
vector<int>b;
int na,nb;
int n,t;
int f[5005][5005][2];
int vis[2][5005];
int w[2][5005];
inline int solve(int k,int i,int j){
	int res=inf;
	int sum=0;
	int tim;
	if (k){
		tim=b[j];
	}
	else{
		tim=a[i];
	}
    while(1){
        if(k){
            while(j<nb && b[j+1]<=tim){
				sum+=tim-b[++j];
			}
            if(i==na && j==nb){
				res=min(res,sum);
				break;
			}
            if(j<nb){
            	res=min(res,sum+f[i][j+1][1]);
			}
			if(i<na){
                if(a[i+1]>=tim+t){
					res=min(res,sum+f[i+1][j][0]);
					break;
				}
				else{
					k=0;
					tim+=t;
				}
            }
			else{
				break;
			}
        }
		else{
            while(i<na && a[i+1]<=tim){
            	sum+=tim-a[++i];
			}
            if(i==na && j==nb){
				res=min(res,sum);
				break;
			}
            if(i<na){
            	res=min(res,sum+f[i+1][j][0]);
			}
            if(j<nb){
                if(b[j+1]>=tim+t){
					res=min(res,sum+f[i][j+1][1]);
					break;
				}
				else{
					k=1;
					tim+=t;
				}
            }
			else{
            	break;
			}
        }
    }
	return res;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	
	cin>>n>>t;
	for (int i=1;i<=n;i++){
		char op;
		int x;
		cin>>op>>x;
		if (op=='A'){
			a.push_back(x);
		}	
		else{
			b.push_back(x);
		}
	}
	na=a.size();
	nb=b.size();
	a.push_back(-t);
	b.push_back(-t);
	sort(a.begin(),a.end());
	sort(b.begin(),b.end());
	if (!na || !nb){
		cout<<0;
		return 0;
	}
	for (int i=na;i>=0;i--){
		for (int j=nb;j>=0;j--){
			for (int k=0;k<=1;k++){
				if (i==na && j==nb){
					break;
				}
				f[i][j][k]=inf;
				if (k){
					if (b[j]<a[i]+t){
						continue;
					}
				} 
				if (!k){
					if (a[i]<b[j]+t){
						continue;
					}
				}
				if (k){
					if(j<nb){
						f[i][j][1]=min(f[i][j][1],f[i][j+1][1]);
					}
					if (i<na){
						if (a[i+1]>=b[j]+t){
							f[i][j][1]=min(f[i][j][1],f[i+1][j][0]);
						}
						else{
							if (vis[1][j]){
								w[1][j]+=b[j]+t-a[i+1];
							}
							else{
								vis[1][j]=1;
								w[1][j]=solve(1,i,j);
								f[i][j][1]=min(f[i][j][1],w[1][j]);
							}
						}
					}
				}
				else{
					if (i<na){
						f[i][j][0]=min(f[i][j][0],f[i+1][j][0]); 
					}
					if (j<nb){
						if (b[j+1]>=a[i]+t){
							f[i][j][0]=min(f[i][j][0],f[i][j+1][1]);
						}
						else{
							if (vis[0][i]){
								w[0][i]+=a[i]+t-b[j+1];
							}
							else{
								vis[0][i]=1;
								w[0][i]=solve(0,i,j);
								f[i][j][0]=min(f[i][j][0],w[0][i]);
							}
						}
					}
				}
			}
		}
	}
	cout<<min(f[1][0][0],f[0][1][1]);
	return 0;
}
```
