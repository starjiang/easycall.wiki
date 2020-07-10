# Easycall Tutorial

### Create a microservice

```
package main
import (
	"flag"

	"github.com/starjiang/easycall-go"
	"github.com/starjiang/elog"
)

type ProfileService struct {
}

func (ps *ProfileService) GetProfile(req *easycall.Request, resp *easycall.Response) {

	user := &UserInfo{}
	req.GetBody(user)
	elog.Infof("head=%v,body=%v", req.GetHead(), user)

	respBody := make(map[string]interface{})
	respBody["name"] = "jiangyouxing"
	respBody["email"] = "starjiang@gmail.com"

	resp.SetHead(req.GetHead()).SetBody(respBody)
}

type UserInfo struct {
	Name string `json:"name"`
	Uid  uint64 `json:"uid"`
	Seq  uint64 `json:"seq"`
}

var port int

func init() {
	flag.IntVar(&port, "port", 8001, "listen port")
}

func main() {
	flag.Parse()
	defer elog.Flush()
	context := easycall.NewEasyServiceContext([]string{"127.0.0.1:2379"})
	context.CreateService("profile", port, &ProfileService{}, 100)
	context.StartAndWait()
}
```