考虑贪心，如果有多种可用的，我们肯定是优先选择尽量小的，因为大的很有可能直接应用到更大的，而小的则需要合成才能应用到后续更大的。

如果我们耗尽了所有的还不行，只能通过合并了，由于合并的损耗是一定的，所以我们肯定尽量用大的来合并，以此用尽量少的合并损耗来得到满足条件的数值。

如果合并不出符合条件的自然无解，否则我们按照和第一步类似的做法来处理合并出的原料就好。

反复重复模拟此操作即可，总时间复杂度大概是 $O((n+m)\log (n+m))$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int C,T;
map<int,int>mp;
int n,m;
int a[1000005];
int k;
 

inline void solve(){
	int ans=0;
	mp.clear();
	cin>>n>>m>>k;
	for (int i=1;i<=n;i++){
		cin>>a[i];
		mp[a[i]]++;
	}
	int flag=1;
	while (m--){
		int x,y;
		cin>>x>>y;
		while (y>0){
            auto it=mp.lower_bound(x);
            if (it==mp.end()){
            	break;
			}
            int val=it->first;
            int cnt=it->second;
            int d=val-x+1;

            int q=y/d;
            if (cnt<=q){
                y-=cnt*d;
                mp.erase(it);
                if (x>1){
                    mp[x-1]+=cnt;
                }
            }
			else{
                int r=y%d;
                mp.erase(it);

                int ct=0;
                if (q>0){
                    if (x>1){
                        mp[x-1]+=q;
                    }
                    ct+=q;
                }
                if (r>0){
                    mp[val-r]++;
                    ct++;
                }
                if (cnt-ct>0){
                	mp[val]+=(cnt-ct);
				}
                y=0;
                break;
            }
        }
        while (y>0 && flag){
            if (!mp.size()){
                flag=0;
                break;
            }
            auto it=prev(mp.end());
            int val=it->first;
            int cnt=it->second;

            if (cnt==1){
                mp.erase(it);
            }
			else{
                it->second--;
            }

            int ct=0;

            while (val<x){
                if (mp.empty()){
                    flag=0;
                    break;
                }

                auto it2=prev(mp.end());
                int w=it2->first;
                int cnt2=it2->second;

                if (cnt2==1){
                    mp.erase(it2);
                }
				else{
                    it2->second--;
                }

                if (val+w<=k){
                    flag=0;
                    break;
                }

                val+=(w-k);
                ct++;
            }

            if (!flag){
            	break;
			}

            ans+=ct;

            int d=val-x+1;

            if (y<=d){
                mp[val-y]++;
                y=0;
            }
			else{
                y-=d;
                if (x>1){
                	mp[x-1]++;
				}
            }
        }
	}
	if (!flag){
    	cout<<"-1\n";
    }
	else{
    	cout<<ans<<'\n';    
	}
	return;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>C>>T;
	while (T--){
        solve();
    }
    return 0;
}
```
