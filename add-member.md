Add an entry in `ssrc/data/members-behavior.html`. The app will load it the appropriate section based on the `MRITeam`, `MEGTeam`, `NIRSTeam`, `DEVTeam`, `AlumniTeam` flags.

For instance to add a member that belongs is `Alumni` and used to work in the `MEG` and `MRI` teams:

``` javascript

// A cool alumni
{
    'id': 'coolalumni',
    'firstname': 'Cool',
    'middlename': '',
    'lastname': 'Alumni',
    'degree': 'PhD',
    'position': 'Assistant Professor',
    'laboratory': '-',
    'institution': 'University of Hawaii',
    'academicposition': '-',
    'academicinstitution': '-',
    'picture': '/images/team/mr_coolpicture_110x135.jpg',
    'email': 'iamthe@email.address',
    'phone': '(666) 666-6666',
    'fax': '(666) 666-6666',
    'address': '6th floor, 123 Brigham Circle',
    'city': 'Boston, 02120 MA',
    'country': 'United States',
    'publications': 'https://hms-harvard.academia.edu/MrCool',
    'MRITeam': true,
    'MEGTeam': true,
    'NIRSTeam': false,
    'DEVTeam': false,
    'AlumniTeam': true,
},

```