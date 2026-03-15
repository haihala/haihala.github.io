<script lang="ts">
	type Social = {
		link: string;
		image: string;
		text: string;
	};
	const socials: Social[] = [
		{
			link: 'https://github.com/haihala',
			text: 'Github',
			image: 'https://cdn-icons-png.flaticon.com/512/25/25231.png'
		},

		{
			link: 'https://bsky.app/profile/haihala.bsky.social',
			text: 'Bluesky',
			image: 'https://web-cdn.bsky.app/static/favicon-32x32.png'
		},
		{
			link: 'https://www.linkedin.com/in/eero-haihala/',
			text: 'Linkedin',
			// Linkedin CDN
			image: 'https://static.licdn.com/aero-v1/sc/h/3loy7tajf3n0cho89wgg0fjre'
		},
		{
			link: 'https://hajhawa.itch.io/',
			text: 'Itch.io',
			image: 'https://itch.io/favicon.ico'
		},
		{
			link: 'mailto:eero.haihala@gmail.com',
			text: 'Email',
			image: 'https://pngimg.com/d/email_PNG11.png'
		}
	];
</script>

<div class="socials">
	{#each socials as social}
		<a href={social.link}>
			<img src={social.image} alt="{social.text} logo" />
			{social.text}
		</a>
	{/each}
</div>

<style>
	img {
		height: 1.5rem;
	}

	div.socials {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: 1rem;
		max-width: 100%;
		margin-top: 1rem;

		& > a {
			display: flex;
			gap: 0.3rem;
			align-items: center;
		}
	}
</style>
