```
export default {
    GET_POKE_LIST(state, list) {
        state.list = [...state.list, ...list]
    },
    GET_POKE_INFO(state, info) {
        state.info = info;
        state.showDetail = true;
    },
    SHOW_DETAIL_LIST(state, show) {
        state.showDetail = show;
    },
    PUT_IS_SCRAP(state) {
        state.isScrap = !state.isScrap
    },
    PUT_POKE_LIST(state) {
        state.list = []
    }
}
```