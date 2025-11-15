<script >
export default{
  data(){
    return{
      name: "Sagar DHungana",
      status: 'pending',
      tasks: ['TAsk one', 'Task two', 'Task three'],
      links: "https:/google.com"
    };
  },
  methods:{
    toggleStatus(){
      if(this.status==='active'){
        this.status='pending'
      }else if(this.status==='pending'){
        this.status='inactive'
      }else{
        this.status='active'
      }

    }
  }
}
</script>

<template></template>
