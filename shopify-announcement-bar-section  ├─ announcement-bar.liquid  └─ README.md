<div class="announcement-bar">
  <p>{{ section.settings.announcement_text }}</p>
</div>

<style>
.announcement-bar {
  background: #000;
  color: #fff;
  text-align: center;
  padding: 10px;
  font-size: 14px;
}
</style>

{% schema %}
{
  "name": "Announcement Bar",
  "settings": [
    {
      "type": "text",
      "id": "announcement_text",
      "label": "Announcement text",
      "default": "Free shipping on orders over $50"
    }
  ],
  "presets": [
    {
      "name": "Announcement Bar"
    }
  ]
}
{% endschema %}
